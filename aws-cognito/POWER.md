---
name: "aws-cognito"
displayName: "Build apps with Amazon Cognito"
description: "Set up, integrate, and debug Amazon Cognito User Pools authentication in web and mobile applications. Covers user pool creation, Amplify client integration, safe pool updates, and diagnosing common auth failures."
keywords: ["cognito", "auth", "authentication", "user pool", "amplify", "sign-in", "sign-up", "mfa", "oauth", "jwt", "token"]
author: "AWS Cognito"
---

# Amazon Cognito User Pools

## Overview

Build authentication into web and mobile applications using Amazon Cognito User Pools. This power provides guided workflows for:

- Creating and configuring Cognito User Pools via CLI, CDK, or CloudFormation
- Integrating authentication in frontend apps using AWS Amplify (the recommended client library)
- Safely updating user pool configuration without silent regressions
- Diagnosing and fixing common auth failures

## When to Use This Power

- Building a new app that needs user sign-up, sign-in, or account management
- Adding Cognito authentication to an existing frontend (React, Next.js, Vue, Angular, etc.)
- Connecting a frontend to an existing Cognito User Pool created outside Amplify
- Debugging auth issues: sign-up disabled, token errors, SDK crashes, blank pages after login
- Updating a user pool's settings (MFA, Lambda triggers, email config) without breaking existing behavior
- Setting up OAuth2/OIDC flows, social identity providers, or passwordless authentication
- Preparing a Cognito-backed app for production (SES email, SMS origination, HTTPS callbacks)

## Available Steering Files

- **setup-workflow.md** — End-to-end workflow for creating a user pool and integrating auth into a frontend app. Start here for new projects.
- **diagnostics.md** — Decision tree and step-by-step guide for diagnosing and fixing Cognito auth failures. Use when something is broken.

## Getting Started

**For new projects or adding auth to an existing app:**

Read the setup workflow steering file first:

```
Call action "readSteering" with powerName="aws-cognito", steeringFile="setup-workflow.md"
```

**For debugging auth issues:**

Read the diagnostics steering file:

```
Call action "readSteering" with powerName="aws-cognito", steeringFile="diagnostics.md"
```

## Key Principles

### Use Amplify, Not amazon-cognito-identity-js

The `aws-amplify` library is the recommended client for Cognito in web and mobile apps. It provides:
- Automatic token refresh and session persistence
- Promise-based APIs with `nextStep` flow control for MFA and challenges
- Built-in support for OAuth, passwordless (OTP, WebAuthn), and social sign-in
- The `<Authenticator>` UI component for drop-in sign-up/sign-in flows

Do not use `amazon-cognito-identity-js` directly. It is a low-level SDK in maintenance mode that requires manual token management, callback-based APIs, and has no support for passwordless or OAuth redirect flows.

```typescript
// ✅ Correct — use aws-amplify
import { signIn, signUp, signOut, getCurrentUser } from 'aws-amplify/auth';

// ❌ Avoid — low-level, maintenance mode
import { CognitoUserPool, CognitoUser } from 'amazon-cognito-identity-js';
```

### Safe User Pool Updates (Read-Modify-Write)

The `UpdateUserPool` API resets omitted parameters to their defaults. This means calling `update-user-pool` with only the field you want to change will silently reset every other field — including disabling self-signup, removing Lambda triggers, and turning off MFA.

Always follow the read-modify-write pattern:

1. `describe-user-pool` to get the current full configuration
2. Merge your changes into the existing config
3. Call `update-user-pool` with the complete merged config

Never call `update-user-pool` with only the fields you want to change.

### App Client Configuration for SPAs

Browser-based applications (React, Vue, Next.js, Angular) must use an app client created with `--no-generate-secret`. Clients with a secret cannot be used from the browser — Amplify auth calls will fail silently or throw cryptic errors.

### Verify Auth End-to-End in a Browser

Do not rely on CLI commands or HTTP status codes to verify that authentication works. An HTTP 200 on a blank page is indistinguishable from an HTTP 200 on a working app. Always verify by:
1. Opening the deployed URL in a browser
2. Completing the sign-up flow
3. Signing in and confirming the authenticated view renders

## Quick Reference

| Task | Approach |
|------|----------|
| Create user pool | `aws cognito-idp create-user-pool` with `--admin-create-user-config '{"AllowAdminCreateUserOnly":false}'` |
| Create app client (SPA) | `aws cognito-idp create-user-pool-client --no-generate-secret` |
| Install client library | `npm install aws-amplify @aws-amplify/ui-react` |
| Configure Amplify | `Amplify.configure({ Auth: { Cognito: { userPoolId, userPoolClientId } } })` |
| Sign up | `import { signUp } from 'aws-amplify/auth'` |
| Sign in | `import { signIn } from 'aws-amplify/auth'` |
| Check self-signup status | `aws cognito-idp describe-user-pool --query 'UserPool.AdminCreateUserConfig'` |
| Create test user (skip email) | `admin-create-user --message-action SUPPRESS` then `admin-set-user-password --permanent` |
| Fix Vite `global` error | `define: { global: 'globalThis' }` in vite.config.ts |
| Safe pool update | `describe-user-pool` → merge changes → `update-user-pool` with full config |

## Troubleshooting Quick Hits

| Error | Cause | Fix |
|-------|-------|-----|
| "User pool does not allow self-signup" | `AllowAdminCreateUserOnly` is `true` | Update pool with `AllowAdminCreateUserOnly: false` (use read-modify-write) |
| "Auth UserPool not configured" | `Amplify.configure()` not called before auth APIs | Move `Amplify.configure()` to app entry point, outside components |
| "global is not defined" | Vite/esbuild doesn't polyfill Node.js globals | Add `define: { global: 'globalThis' }` to vite.config.ts |
| "NotAuthorizedException" on sign-in | Wrong password or auth flow not enabled | Check `ExplicitAuthFlows` on the app client |
| Blank page after sign-in | SPA routing not configured on hosting | Add rewrite rule: all non-file paths → `/index.html` (200) |
| "User is not confirmed" | Email verification pending | User must enter confirmation code, or use `admin-confirm-sign-up` |
| Client secret error | App client has a secret | Recreate client with `--no-generate-secret` |
| Lambda env var `AWS_REGION` fails | Reserved environment variable | Use `APP_REGION` or `COGNITO_REGION` instead |
