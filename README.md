# Lexmount Authentication SDK

Public distribution of the Lexmount browser and Node.js authentication SDKs.

## Add sign-in with an agent

Install the [Lexmount authentication skill](https://sso.lexmount.com/docs/skills/lexmount-auth/SKILL.md), complete the MCP OAuth authorization when prompted, and ask your agent:

> Add Lexmount sign-in to my website.

The agent uses the MCP integration guide to configure the application and install the SDK. Application management requires developer access. Production environments require administrator approval.

## Install manually

Node.js 22.12 or newer is required for the Node SDK.

Browser SDK:

```sh
npm install https://github.com/lexmount/lexmount-auth-sdk/releases/download/v0.9.2/saas-auth-sdk-0.9.2.tgz
```

Optional business backend:

```sh
npm install https://github.com/lexmount/lexmount-auth-sdk/releases/download/v0.9.2/saas-auth-node-0.9.2.tgz
```

Downloads require no GitHub account, package registry token, or company network. The Node package automatically fetches its matching browser SDK dependency from the same public Release.

```js
// Browser
import { createWebAuthClient } from '@saas-auth/sdk/web';

// Business backend
import { createTokenVerifier } from '@saas-auth/node/verify';
```

Use the verified `userId` to associate business data with a user. `name` is display-only. The Node verifier calls the authentication service; it does not perform local JWT verification. Server keys belong only on the backend.

Existing server-managed integrations can continue to use the SDKs' root imports. This release changes package distribution, not login providers or authentication policies.

See the [integration guide](https://sso.lexmount.com/#/guide) and [Web SDK reference](https://sso.lexmount.com/docs/web-sdk-integration.md).

## Releases and integrity

[Release v0.9.2](https://github.com/lexmount/lexmount-auth-sdk/releases/tag/v0.9.2) contains:

- `saas-auth-sdk-0.9.2.tgz`
- `saas-auth-node-0.9.2.tgz`
- `manifest.json` with package URLs, SHA-256 hashes, and npm integrity values
- `SHA256SUMS`

Install using a versioned Release URL and commit the resulting npm lockfile. Published release assets must not be replaced; fixes use a new version.

This repository distributes SDK packages and documentation. It does not contain the authentication service source, deployment configuration, or credentials. Other `@saas-auth/*` packages are not part of this release.
