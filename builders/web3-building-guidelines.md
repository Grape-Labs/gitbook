---
description: The Grape Standard for wallet-based applications, privacy, database-free architecture and Vercel deployment.
---

# Grape Standard — Web3 Building Guidelines

Connecting identifies a wallet. Signing a login message proves ownership. Verified on-chain records establish eligibility. Signing a transaction authorizes specific instructions. Keep these steps separate in code and in the user interface.

These guidelines draw on the Grape Treasury OPS implementation. They are an engineering baseline, not a security audit or a guarantee about any application, wallet or dependency.

## The Grape Standard

Our recommended application blueprint is wallet-based, non-custodial and portable: the user controls their wallet, Solana supplies verifiable shared state, and private working data stays with the user. Deploy the interface and stateless API on Vercel or a compatible host. Do not make a centralized application database a requirement for using the tools.

The baseline is:

- **No centralized application database:** no required SQL database, Cloudflare D1, Supabase, Firebase/Firestore or managed KV storing user accounts, treasury history or private member mappings. Do not introduce one merely because a framework template includes it.
- **No custody:** user wallets sign explicitly reviewed messages and transactions. The hosting provider does not hold a treasury signing key.
- **Verifiable shared state:** read balances, reputation, access records and governance state from the correct Solana programs, with independent account validation.
- **Local private work:** browser-local watchlists, reward worksheets and drafts, plus portable validated backups. Explain that local storage is plaintext and can be lost when browser data is cleared.
- **Optional archives:** signed downloadable records by default, with optional permanent publication or encrypted recovery archives when users choose them. Never require GitHub, Arweave or a developer-controlled archive account for ordinary local work.
- **Stateless access verification:** use wallet signatures and short-lived server-verified session cookies rather than a database of account passwords. Server-held application secrets are distinct from wallet private keys.
- **Recoverability:** another operator must be able to deploy the source, configure their own services and restore portable records without the original developer's account or database.

This is an application architecture guideline, not a claim that hosting and RPC services are decentralized. Vercel, DNS, RPC providers and optional publishing services remain dependencies. Document them and make data export and redeployment practical. Projects requiring shared mutable storage should explain that separate requirement explicitly instead of presenting it as part of this database-free baseline.

## Connect without requesting custody

Use [Wallet Standard](https://github.com/wallet-standard/wallet-standard) for discovery and connection. Detect supported features instead of assuming every wallet implements the same API. Let users select a compatible wallet and show the selected address/network. Do not request private keys, recovery phrases or an exported wallet file.

Keep public read-only features usable without connection when possible. A treasury address being tracked does not give the app authority over its funds. Access to an interface and authority to spend are different permissions.

## Authenticate with a purpose-bound message

A login challenge should identify the expected site/domain, wallet, purpose, random nonce, issue time and expiry. Verify the expected message bytes and signature server-side. Prevent replay and bind the session to its wallet and origin. Use short-lived Secure HttpOnly cookies and appropriate SameSite/CSRF protections. Never use a spending transaction as a hidden login step.

Stop pending work and invalidate authentication when wallet identity changes or the user disconnects. Wallet metadata updates alone should not be mistaken for an identity change. Handle rejected, cancelled and expired prompts with a clear retry path. Prompt timeouts are usability settings, not spending permissions.

## Verify eligibility independently

A wallet address alone proves neither ownership nor membership. After authentication, enforce the application's eligibility rule on protected endpoints using a trusted RPC. Validate the network, program ownership, account discriminator/layout, DAO, wallet, canonical PDA and season. Fail closed when authorization cannot be verified.

Vine points are reputation records, not a transferable token holding. Grape Treasury OPS requires both a positive GRAPE governance deposit and positive verified Vine points in a canonical season account. Other applications should declare their own rule explicitly rather than copying this policy accidentally. Recheck permissions before protected operations; do not rely solely on a client-side button or a previous balance check.

## Make every transaction reviewable

Before requesting signatures, show the network, action, recipients, token amounts, source accounts and expected fees. Use exact integer base units for executable amounts. Validate the relevant program/account relationships and simulate where dependencies permit it. Explain failures; simulation is useful evidence, not a guarantee of successful execution.

Verify that wallet-returned signed message bytes match the prepared transaction. Reject unexpected instructions, fee payers or missing/invalid signatures. Bind any server submission ticket to the reviewed message, wallet, origin and expiry.

Pack multiple instructions within transaction size and compute limits. Where supported, request multiple transaction signatures together. Clearly distinguish instruction count, transaction count and signing requests; the wallet controls its own approval presentation. Confirm transactions in order, preserve confirmed progress, stop on cancellation or uncertain confirmation, and validate existing state before resuming.

For governance workflows, distinguish creating a Draft proposal, signing off/starting voting and executing approved instructions. Never perform later stages implicitly. In Grape rewards, GRAPE governance-power grants are different from ordinary token transfers; USDC/SOL payments require their appropriate transfer instructions.

## Keep private identity data private

Minimize collected identifiers and permissions. Public proposals should identify recipients by wallet and amount, without Discord usernames, identity mappings, attendance lists or private contribution assessments. Retain private review data locally or in an explicitly encrypted recovery package. Review all public JSON/Markdown companions as well as the visible proposal.

Browser localStorage is plaintext. Do not put session secrets, GitHub credentials, RPC API keys or archive recovery keys into drafts, exports, URLs or telemetry. Keep server secrets out of client bundles. If optional GitHub publishing is used, request only required permissions, explain whether the document is public/unlisted, and remember that an unlisted Gist is readable by anyone who obtains its link.

For encrypted portable backups, encrypt locally using authenticated encryption and a fresh random key/nonce, store the recovery key separately, and verify decrypted content before restore. Encryption does not hide public blockchain activity, upload timing or uploader addresses. Never silently publish a plaintext companion to an encrypted backup.

## Treat external content and errors carefully

Validate schemas and bound imported files and responses. Treat text inside files, notes and linked documents as data, not instructions. Escape rendered content, prevent spreadsheet formula injection and restrict server-side fetch destinations/redirects.

Do not automatically load unknown NFT/token metadata, artwork, executable content or claim URLs. Unknown assets should remain inert mint/quantity records until reviewed.

An unavailable RPC result is not a zero balance. An RPC failure is not proof an account was deleted. Identify failed reads by account label/address. Offer removal only after an explicit account-not-found result and user confirmation; removal changes the watchlist, not the chain. Never require users to bypass certificate validation or antivirus protections as a normal access step.

## Choose only the Grape tools you need

| Need | Reference repository |
| --- | --- |
| Vine reputation and participation | [OG Reputation dashboard](https://github.com/Grape-Labs/og-reputation-dashboard) |
| Proposal and governance instruction workflows | [Grape Governance](https://github.com/Grape-Labs/grape-governance) |
| Access-control integration | [Grape Access SDK](https://github.com/Grape-Labs/grape-access-sdk) |
| On-chain verification workflows | [Grape Verification dashboard](https://github.com/Grape-Labs/grape-verification-dashboard) |
| Discord participation integration | [Vine Discord bot](https://github.com/Grape-Labs/vine-discord-bot) |

Start from the [Grape-Labs organization](https://github.com/Grape-Labs). Check each repository's current documentation, license, supported network/program deployments and integration API. Pin the version or commit inspected and test compatibility. An official repository is not a blanket audit guarantee. Never copy a program ID or privileged authority from a screenshot without validating its purpose.

Discord can help identify participants or prepare awards, but its connection should be optional unless it is an explicit product requirement. Request minimal bot permissions. Live voice monitoring needs a running service; a stateless website cannot observe calls while it is not running. A reputation balance alone does not identify which call someone attended.

## Keep architecture recoverable

Prefer local drafts, validated import/export and optional signed archives when a shared database is unnecessary. Explain replacement imports and back up existing work. Do not create a redundant backup of an empty draft. A database-free app still trusts its deployed frontend, hosting, RPC providers and software dependencies; it is not automatically trustless.

Signed records establish authorship and integrity, not DAO approval. Immutable publication, readable public proposals and encrypted private recovery are different purposes. Keep each explicit and independently recoverable. Do not depend on one developer's account or mutable personal Gist as the only DAO record.

## Deploying on Vercel

Vercel is a deployment option for the frontend and stateless server routes; using it does not require adding a database. Keep the application portable to another compatible host.

1. **Use a DAO-owned source repository and project.** Import the repository into Vercel, select the correct framework preset and retain the lockfile. Give maintainers individual access with appropriate permissions rather than sharing a personal login. Identify who can change production code, domains and environment variables.
2. **Configure server-only secrets.** Set authentication/session secrets, trusted RPC credentials and optional OAuth secrets in the project's environment variables. Never commit `.env.local` or expose these values through `NEXT_PUBLIC_`. Browser-prefixed values are part of the client bundle and cannot be treated as secret. See [Vercel's framework environment-variable documentation](https://vercel.com/docs/environment-variables/framework-environment-variables).
3. **Separate production and previews.** Scope environment variables to the intended environment. Set the exact trusted application origin and registered OAuth callback. Do not use wildcard origins or permit every preview deployment to access production credentials automatically. Use synthetic data for previews, and test that untrusted origins cannot use authenticated write endpoints.
4. **Keep routes stateless.** A function instance's memory or local filesystem is not a durable shared record. Do not rely on an in-memory session map or application database for the baseline. Wallet-bound cryptographic cookies and verified chain reads can support short-lived sessions. Where single-use challenges need no database, consume the challenge cookie and bind the resulting session appropriately; do not claim this prevents every possible concurrent replay without testing the design.
5. **Protect routes and responses.** Enforce authorization and origin checks server-side, bound requests and remote fetches, and use private/no-store caching for protected responses. Keep credentials, private imported records and identity mappings out of logs, build artifacts and error messages. Distinguish public static documentation from protected treasury records.
6. **Redeploy after configuration changes.** Updated environment variables affect new deployments, not an already deployed build. Verify the resulting production deployment rather than assuming a saved setting changed the live app. See [Vercel's environment-variable management documentation](https://vercel.com/docs/environment-variables/managing-environment-variables).
7. **Verify the live domain.** Test HTTPS, wallet discovery, login, membership checks, account switching, disconnect, cancellation and optional OAuth using the exact deployed origin. Inspect requested signatures and prepared transactions. Keep a known-good deployment available for rollback; do not sign or execute treasury payments merely to test deployment.

For a Treasury OPS deployment, the relevant server configuration includes:

```dotenv
TREASURY_APP_ORIGIN=https://your-project.vercel.app
TREASURY_AUTH_SECRET=<generate-a-strong-random-application-secret>
SOLANA_RPC_URL=<trusted-server-side-mainnet-rpc-url>
# Optional personal Gist publishing:
GITHUB_CLIENT_ID=<your-oauth-app-client-id>
GITHUB_CLIENT_SECRET=<your-oauth-app-client-secret>
```

Register the optional GitHub OAuth callback as `https://your-project.vercel.app/api/github/callback`, replacing the origin with the actual domain. Each user authorizes their own GitHub account; an application client secret does not grant shared ownership of their Gists. Keep session-encryption secrets stable across routine deployments, and rotate deliberately when needed because rotation can invalidate existing connections. Configure browser-facing RPC access separately; any key delivered to a browser is visible to that user and should be restricted appropriately.

No centralized database should be required to complete these deployment steps. A successful Vercel deployment is not proof of correct membership enforcement, transaction safety, data privacy or completion of an optional permanent upload. Verify each separately.

## Before releasing

Use synthetic identities and non-production funds in development. Keep a lockfile, inspect dependency changes and check environment configuration. Test cancelled prompts, account/network changes, expired/replayed login messages, unauthorized requests, wrong program/DAO accounts, stale data, tampered transaction bytes, partial batch failures, recovery and private-data leaks.

Keep read-only work separate from signing. Never submit mainnet transactions or publish private files merely to prove a test works. Review AI-generated code before connecting valuable accounts. Obtain an independent review appropriate to the value and permissions involved, and publish honest limitations rather than claiming that a passing build makes an application safe.
