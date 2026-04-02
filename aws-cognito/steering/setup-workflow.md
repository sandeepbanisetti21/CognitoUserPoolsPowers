# Cognito Setup Workflow

End-to-end workflow for creating a Cognito User Pool and integrating authentication into a web application.

## When to Use This Workflow

- Building a new app that needs user authentication
- Adding Cognito auth to an existing frontend
- Connecting to an existing Cognito User Pool from a new frontend

---

## Step 1: Validate Prerequisites

Run these checks before proceeding:

1. **AWS CLI configured**
   ```bash
   aws sts get-caller-identity
   ```

2. **Node.js 18+** (for frontend integration)
   ```bash
   node --version
   ```

If AWS credentials are not configured, **STOP** and tell the user:

```
AWS credentials are required. Set up credentials with:
- `aws configure` for access keys
- `aws sso login` for IAM Identity Center

Then restart this conversation.
```

---

## Step 2: Determine the Path

Ask the user which scenario applies:

| Scenario | Path |
|----------|------|
| Need a new user pool + frontend auth | Follow Steps 3 → 4 → 5 → 6 |
| Have an existing user pool, need frontend auth | Skip to Step 5 |
| Using Amplify Gen 2 backend (code-first) | Follow Step 3b → 5 → 6 |

---

## Step 3a: Create User Pool via CLI

Create a user pool with self-signup enabled and email as the login mechanism:

```bash
aws cognito-idp create-user-pool \
  --pool-name "<AppName>UserPool" \
  --auto-verified-attributes email \
  --username-attributes email \
  --policies '{"PasswordPolicy":{"MinimumLength":8,"RequireUppercase":true,"RequireLowercase":true,"RequireNumbers":true,"RequireSymbols":false}}' \
  --schema '[{"Name":"email","Required":true,"Mutable":true}]' \
  --admin-create-user-config '{"AllowAdminCreateUserOnly":false}' \
  --region <region>
```

Save the `UserPool.Id` from the response.

**CRITICAL:** The `--admin-create-user-config '{"AllowAdminCreateUserOnly":false}'` flag is required. Without it, self-signup defaults to disabled and users cannot register.

**IMPORTANT:** After creating the pool, always verify self-signup is actually enabled — in rare cases the setting may not persist. If `describe-user-pool` shows `AllowAdminCreateUserOnly: true`, use the safe update pattern (Step 4) to fix it immediately.

### Create the App Client

```bash
aws cognito-idp create-user-pool-client \
  --user-pool-id <pool-id> \
  --client-name "<AppName>Client" \
  --no-generate-secret \
  --explicit-auth-flows ALLOW_USER_SRP_AUTH ALLOW_REFRESH_TOKEN_AUTH ALLOW_USER_PASSWORD_AUTH \
  --supported-identity-providers COGNITO \
  --region <region>
```

Save the `UserPoolClient.ClientId` from the response.

**Why `--no-generate-secret`?** Browser apps cannot securely store a client secret. If the client has a secret, Amplify auth calls will fail.

### Verify the Pool

```bash
# Confirm self-signup is enabled
aws cognito-idp describe-user-pool \
  --user-pool-id <pool-id> \
  --query 'UserPool.AdminCreateUserConfig.AllowAdminCreateUserOnly' \
  --region <region>
# Must return: false

# Confirm no client secret
aws cognito-idp describe-user-pool-client \
  --user-pool-id <pool-id> \
  --client-id <client-id> \
  --query 'UserPoolClient.ClientSecret' \
  --region <region>
# Must return: None/null
```

---

## Step 3b: Create User Pool via Amplify Gen 2 (Alternative)

If the user prefers infrastructure-as-code, use Amplify Gen 2's TypeScript backend:

```typescript
// amplify/auth/resource.ts
import { defineAuth } from '@aws-amplify/backend';

export const auth = defineAuth({
  loginWith: {
    email: true,
  },
});
```

Deploy with:
```bash
npx ampx sandbox   # development
npx ampx deploy    # production
```

This approach manages the full pool config declaratively and avoids the `update-user-pool` reset issue entirely.

---

## Step 4: Safe User Pool Updates

If you need to modify the user pool after creation (add Lambda triggers, enable MFA, change email settings), always use the read-modify-write pattern.

### Why This Matters

The `UpdateUserPool` API treats omitted parameters as "reset to default." Calling it with only the field you want to change silently resets everything else. The most dangerous resets:

| Field Omitted | Default It Resets To | Impact |
|---------------|---------------------|--------|
| `AdminCreateUserConfig` | `AllowAdminCreateUserOnly: true` | Self-signup silently disabled |
| `LambdaConfig` | `{}` (empty) | All Lambda triggers removed |
| `MfaConfiguration` | `OFF` | MFA disabled |
| `AutoVerifiedAttributes` | `[]` | Auto-verification disabled |

The API returns HTTP 200 (success) even when it resets critical settings.

### The Safe Pattern

```bash
# 1. Get current config
aws cognito-idp describe-user-pool --user-pool-id <pool-id> --region <region> > pool-config.json

# 2. Extract only the mutable fields (describe returns read-only fields that update rejects)
# Read-only fields to REMOVE: Id, Name, Status, Arn, CreationDate, LastModifiedDate,
#   SchemaAttributes, AliasAttributes, UsernameAttributes, EstimatedNumberOfUsers,
#   UsernameConfiguration, UserPoolTier

# 3. Apply your changes to the extracted config

# 4. Call update-user-pool with the FULL config
aws cognito-idp update-user-pool --cli-input-json file://pool-update.json --region <region>
```

**Example — enabling MFA without breaking self-signup:**

```bash
# WRONG — this disables self-signup:
aws cognito-idp update-user-pool --user-pool-id <pool-id> --mfa-configuration ON

# RIGHT — preserve all existing settings:
aws cognito-idp describe-user-pool --user-pool-id <pool-id> --region <region> \
  | jq '.UserPool | {
      UserPoolId: .Id,
      Policies: .Policies,
      AdminCreateUserConfig: .AdminCreateUserConfig,
      AutoVerifiedAttributes: .AutoVerifiedAttributes,
      MfaConfiguration: "ON",
      LambdaConfig: (.LambdaConfig // {}),
      AccountRecoverySetting: (.AccountRecoverySetting // null),
      EmailConfiguration: (.EmailConfiguration // {}),
      VerificationMessageTemplate: (.VerificationMessageTemplate // {})
    } | with_entries(select(.value != null))' > pool-update.json

aws cognito-idp update-user-pool --cli-input-json file://pool-update.json --region <region>
```

---

## Step 5: Frontend Integration with Amplify

### Install Dependencies

```bash
npm install aws-amplify @aws-amplify/ui-react
```

### Configure Amplify

In the app entry point (`main.tsx`, `App.tsx`, `_app.tsx`, or `layout.tsx`), configure Amplify before any component renders:

```typescript
import { Amplify } from 'aws-amplify';

Amplify.configure({
  Auth: {
    Cognito: {
      userPoolId: '<your-pool-id>',
      userPoolClientId: '<your-client-id>',
      loginWith: {
        email: true,
      },
    },
  },
});
```

**Common mistake:** Placing `Amplify.configure()` inside a React component. It must run at the module level, before any component mounts.

**If using Amplify Gen 2 backend:** The `amplify_outputs.json` file is generated automatically. Import and pass it instead:

```typescript
import { Amplify } from 'aws-amplify';
import outputs from '../amplify_outputs.json';

Amplify.configure(outputs);
```

### Add Authentication UI

**Option A: Authenticator Component (recommended for quick setup)**

```tsx
import { Authenticator } from '@aws-amplify/ui-react';
import '@aws-amplify/ui-react/styles.css';

function App() {
  return (
    <Authenticator>
      {({ signOut, user }) => (
        <main>
          <h1>Hello {user?.username}</h1>
          <button onClick={signOut}>Sign out</button>
        </main>
      )}
    </Authenticator>
  );
}
```

**Option B: Custom UI with Amplify Auth APIs**

```typescript
import { signUp, signIn, confirmSignUp, signOut, getCurrentUser } from 'aws-amplify/auth';

// Sign up
const { nextStep } = await signUp({
  username: email,
  password,
  options: { userAttributes: { email } },
});
// ALWAYS check nextStep — it tells you if confirmation is needed

// Confirm sign up
await confirmSignUp({ username: email, confirmationCode: code });

// Sign in
const { nextStep: signInStep } = await signIn({ username: email, password });

switch (signInStep.signInStep) {
  case 'DONE':
    break; // authenticated
  case 'CONFIRM_SIGN_UP':
    break; // needs confirmation
  case 'CONFIRM_SIGN_IN_WITH_SMS_CODE':
  case 'CONFIRM_SIGN_IN_WITH_EMAIL_CODE':
  case 'CONFIRM_SIGN_IN_WITH_TOTP_CODE':
    break; // MFA challenge
  case 'CONFIRM_SIGN_IN_WITH_NEW_PASSWORD_REQUIRED':
    break; // force change password
}

// Get current user
const user = await getCurrentUser();

// Sign out
await signOut();
```

### Vite / Modern Bundler Setup

Vite and other modern bundlers do not polyfill Node.js globals. Add to `vite.config.ts`:

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  define: {
    global: 'globalThis',
  },
});
```

Or add to `index.html` before any scripts:

```html
<script>
  if (typeof global === 'undefined') { window.global = window; }
</script>
```

---

## Step 6: Production Readiness

Before deploying to production:

- **Email:** Cognito default email is limited to 50/day. Configure Amazon SES: verify your sender domain, request production access, then set `EmailSendingAccount: DEVELOPER` on the pool.
- **SMS:** Request an origination number in Amazon Pinpoint. If your account is in the SMS sandbox, add destination phone numbers.
- **SPA Routing:** If hosting on Amplify Hosting, CloudFront+S3, or similar, add a rewrite rule so all non-file paths serve `index.html`:
  - Source: `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json)$)([^.]+$)/>`
  - Target: `/index.html`
  - Type: 200 (Rewrite)
- **HTTPS:** Cognito requires HTTPS for callback URLs in production.
- **Self-signup:** Run `describe-user-pool` one more time to confirm `AllowAdminCreateUserOnly: false`.

---

## Summary

After completing this workflow:
1. A Cognito User Pool exists with self-signup enabled
2. An app client exists without a client secret
3. The frontend is configured with Amplify and can sign up, confirm, and sign in users
4. The pool can be safely updated without silent regressions
