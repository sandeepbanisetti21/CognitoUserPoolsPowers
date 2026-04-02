# Cognito Auth Diagnostics

Step-by-step guide for diagnosing and fixing Cognito authentication failures.

## When to Use This Guide

- Users cannot sign up ("User pool does not allow self-signup")
- Users cannot sign in (NotAuthorizedException, User not confirmed, etc.)
- Frontend shows blank page or errors after sign-in
- Amplify throws configuration errors
- Auth works in CLI but not in the browser

---

## Diagnostic Sequence

Run these checks in order. Each check identifies a specific failure mode and its fix.

### Check 1: Is Self-Signup Enabled?

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id <pool-id> \
  --query 'UserPool.AdminCreateUserConfig.AllowAdminCreateUserOnly' \
  --region <region>
```

**Expected:** `false`

**If `true`:** Self-signup is disabled. Users cannot register. This is the most common silent failure — it can happen when `update-user-pool` is called without including `AdminCreateUserConfig`, but it has also been observed immediately after `create-user-pool` even when `AllowAdminCreateUserOnly: false` was specified. Always verify after creation, not just after updates.

**Fix:** Use the read-modify-write pattern (see setup-workflow.md Step 4) to update the pool with `AllowAdminCreateUserOnly: false`. Do NOT just call:
```bash
# ❌ WRONG — this resets other settings
aws cognito-idp update-user-pool --user-pool-id <pool-id> \
  --admin-create-user-config '{"AllowAdminCreateUserOnly":false}'
```

### Check 2: Does the App Client Have a Secret?

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id <pool-id> \
  --client-id <client-id> \
  --query 'UserPoolClient.ClientSecret' \
  --region <region>
```

**Expected:** `None` or `null`

**If a string is returned:** The client has a secret. Browser-based apps cannot use client secrets. Amplify will fail silently or throw cryptic errors.

**Fix:** Create a new app client with `--no-generate-secret` and update the frontend config to use the new client ID.

### Check 3: Are the Right Auth Flows Enabled?

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id <pool-id> \
  --client-id <client-id> \
  --query 'UserPoolClient.ExplicitAuthFlows' \
  --region <region>
```

**Expected:** Should include `ALLOW_USER_SRP_AUTH` (Amplify default) and `ALLOW_REFRESH_TOKEN_AUTH`.

**If missing:** Amplify uses SRP auth by default. Without `ALLOW_USER_SRP_AUTH`, sign-in will fail with `NotAuthorizedException`.

**Fix:**
```bash
aws cognito-idp update-user-pool-client \
  --user-pool-id <pool-id> \
  --client-id <client-id> \
  --explicit-auth-flows ALLOW_USER_SRP_AUTH ALLOW_REFRESH_TOKEN_AUTH ALLOW_USER_PASSWORD_AUTH \
  --region <region>
```

### Check 4: Is Amplify Configured Correctly?

Look for these errors in the browser console:

**"Auth UserPool not configured"**
- `Amplify.configure()` was not called, or was called after an auth API was invoked
- Fix: Move `Amplify.configure()` to the app entry point (`main.tsx`, `_app.tsx`, `layout.tsx`), outside any component

**"global is not defined"**
- Vite or another modern bundler doesn't polyfill Node.js globals
- Fix: Add `define: { global: 'globalThis' }` to `vite.config.ts`

**"process is not defined"**
- Same bundler polyfill issue
- Fix: Add `define: { global: 'globalThis', 'process.env': {} }` to `vite.config.ts`

### Check 5: Can a Test User Authenticate?

Create a test user that bypasses email verification:

```bash
# Create user
aws cognito-idp admin-create-user \
  --user-pool-id <pool-id> \
  --username testuser@example.com \
  --temporary-password 'TempPass123!' \
  --user-attributes Name=email,Value=testuser@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS \
  --region <region>

# Set permanent password
aws cognito-idp admin-set-user-password \
  --user-pool-id <pool-id> \
  --username testuser@example.com \
  --password 'TestPass123!' \
  --permanent \
  --region <region>

# Test auth
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id <client-id> \
  --auth-parameters USERNAME=testuser@example.com,PASSWORD='TestPass123!' \
  --region <region>
```

**Expected:** `AuthenticationResult` with `AccessToken`, `IdToken`, `RefreshToken`.

**Common errors:**
- `"User is not confirmed"` → Email verification is blocking. Use `admin-confirm-sign-up` or create users with `admin-create-user` + `admin-set-user-password --permanent`.
- `"User does not exist"` → User creation failed or username doesn't match.
- `"NotAuthorizedException: Incorrect username or password"` → Wrong password or `USER_PASSWORD_AUTH` not in `ExplicitAuthFlows`.
- `"InvalidParameterException"` → `USER_PASSWORD_AUTH` not enabled on this client.

**Cleanup:**
```bash
aws cognito-idp admin-delete-user \
  --user-pool-id <pool-id> \
  --username testuser@example.com \
  --region <region>
```

### Check 6: Does the Deployed App Load?

If the backend auth works but the deployed app shows a blank page:

1. **Open browser DevTools → Console.** Look for JavaScript errors.
2. **Open browser DevTools → Network.** Check if JS/CSS files return HTML instead of their actual content.

**If JS/CSS files return HTML:** SPA routing is not configured. The hosting platform is serving `index.html` for all paths, including asset paths.

**Fix for Amplify Hosting:** Add a redirect rule:
- Source: `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json)$)([^.]+$)/>`
- Target: `/index.html`
- Type: 200 (Rewrite)

**Fix for CloudFront + S3:** Set the error page to return `/index.html` with status 200 for 403 and 404 errors.

**If no JS errors but page is blank after sign-in:**
- Check that the Authenticator component's children render correctly
- Verify `@aws-amplify/ui-react/styles.css` is imported
- Check that auth state is being passed to child components

---

## Decision Tree

```
Auth not working?
│
├─ Sign-up fails
│  ├─ "User pool does not allow self-signup"
│  │  └─ Check 1: AllowAdminCreateUserOnly is true → fix with read-modify-write
│  ├─ "InvalidParameterException"
│  │  └─ Check required attributes — email must be in schema if using email login
│  └─ No error but no confirmation code arrives
│     └─ Check email config: Cognito default = 50 emails/day. Configure SES for production.
│
├─ Sign-in fails
│  ├─ "NotAuthorizedException"
│  │  └─ Check 3: auth flows. Check password. Check user status (CONFIRMED vs FORCE_CHANGE_PASSWORD).
│  ├─ "User is not confirmed"
│  │  └─ User needs to enter confirmation code or be admin-confirmed
│  ├─ "UserNotFoundException"
│  │  └─ User doesn't exist. Check if sign-up actually succeeded.
│  └─ "Auth UserPool not configured"
│     └─ Check 4: Amplify.configure() not called or called too late
│
├─ Frontend errors
│  ├─ "global is not defined"
│  │  └─ Check 4: Vite polyfill needed
│  ├─ Blank page after sign-in
│  │  └─ Check 6: SPA routing, CSS import, component rendering
│  └─ Auth works once but breaks on refresh
│     └─ Amplify handles token persistence automatically. Check that Amplify.configure()
│        runs on every page load (not conditionally).
│
├─ Lambda integration fails
│  ├─ All Lambdas error after adding env vars
│  │  └─ Check if AWS_REGION was set as env var — it's reserved. Use APP_REGION instead.
│  └─ Lambda triggers disappeared
│     └─ Check 1 variant: update-user-pool was called without LambdaConfig, resetting it to {}
│
└─ Pool config changed unexpectedly
   └─ An update-user-pool call reset omitted fields. Use describe-user-pool to check
      current state and re-apply the correct config with read-modify-write.
```

---

## Common Patterns

### Testing Auth Without Email Verification

For development and testing, create users that skip email verification entirely:

```bash
aws cognito-idp admin-create-user \
  --user-pool-id <pool-id> \
  --username user@example.com \
  --user-attributes Name=email,Value=user@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS \
  --region <region>

aws cognito-idp admin-set-user-password \
  --user-pool-id <pool-id> \
  --username user@example.com \
  --password 'Password123!' \
  --permanent \
  --region <region>
```

### Checking Full Pool Configuration

Dump the complete pool config to review all settings:

```bash
aws cognito-idp describe-user-pool \
  --user-pool-id <pool-id> \
  --region <region> \
  | jq '{
      SelfSignup: (if .UserPool.AdminCreateUserConfig.AllowAdminCreateUserOnly then "DISABLED" else "ENABLED" end),
      MFA: .UserPool.MfaConfiguration,
      AutoVerified: .UserPool.AutoVerifiedAttributes,
      EmailConfig: .UserPool.EmailConfiguration.EmailSendingAccount,
      LambdaTriggers: (.UserPool.LambdaConfig | keys),
      PasswordPolicy: .UserPool.Policies.PasswordPolicy
    }'
```

### Checking App Client Configuration

```bash
aws cognito-idp describe-user-pool-client \
  --user-pool-id <pool-id> \
  --client-id <client-id> \
  --region <region> \
  | jq '{
      HasSecret: (.UserPoolClient.ClientSecret != null),
      AuthFlows: .UserPoolClient.ExplicitAuthFlows,
      IdProviders: .UserPoolClient.SupportedIdentityProviders,
      CallbackURLs: .UserPoolClient.CallbackURLs,
      LogoutURLs: .UserPoolClient.LogoutURLs
    }'
```
