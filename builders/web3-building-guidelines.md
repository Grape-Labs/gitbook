---
description: Shared building guidelines across Grape interfaces, SDKs, Solana programs, identity, reputation, access and integrations.
---

# Grape Standard — Web3 Building Guidelines

Connecting identifies a wallet. Signing a login message proves ownership. Verified on-chain records establish eligibility. Signing a transaction authorizes specific instructions. Keep these steps separate in code and in the user interface.

These guidelines apply across the Grape ecosystem: web interfaces, SDKs, Solana programs, reputation spaces, access control, identity, verification, governance and external integrations. Apply the relevant principles to each component rather than copying one application’s architecture or eligibility rules. They are an engineering baseline, not a security audit or a guarantee about any application, wallet or dependency.

## The Grape Standard

Our recommended approach is non-custodial, verifiable, privacy-conscious and portable. Users control their wallets, Solana supplies shared state where appropriate, and applications request only the permissions their features need. Choose the Grape primitives that fit the product; a reputation viewer, access-management interface and governance client do not need identical workflows.

The baseline is:

- **No required centralized application database for the core experience:** do not add a hosted user database, SQL service or managed KV merely because a starter template includes one. Keep authoritative permissions and records verifiable through the relevant programs. Prefer local preferences, portable files and optional archives for user-owned working data.
- **No custody by default:** applications must not request or hold users’ recovery phrases or private keys. Any separately operated signing authority must be an explicit, narrowly scoped protocol/integration requirement with documented permissions and key management—not an undocumented application wallet.
- **Explicit trust boundaries:** distinguish the wallet, browser, server, RPC, on-chain program, external identity provider and automation service. Do not treat a frontend permission check as program-level authorization.
- **Minimal private data:** retain only identifiers needed for the chosen feature. Explain what is local, on-chain, public, encrypted or shared with another service.
- **Modular integrations:** authentication, reputation, identity, access, governance and publication are separate capabilities. Do not require unrelated services or all Grape products to use one feature.
- **Recoverability and portability:** document configuration and provide suitable exports so another operator can maintain the project without depending on the original developer’s personal account or opaque database.

If a particular integration needs persistent off-chain coordination, an index or a long-running worker, document why, what it stores, who controls it, its retention and its recovery path. Do not turn that integration’s dependency into an unexplained requirement for every Grape application. A hosted index can assist discovery; it should not silently override authoritative on-chain permissions.

Database-free does not mean server-free or automatically trustless. Hosting, DNS, RPC providers, package registries and optional storage services remain dependencies. State these limits and make redeployment practical.

## Connect without requesting custody

Use [Wallet Standard](https://github.com/wallet-standard/wallet-standard) for discovery and connection. Detect supported features instead of assuming every wallet implements the same API. Let users select a compatible wallet and show the selected address/network. Do not request private keys, recovery phrases or an exported wallet file.

Keep public read-only features usable without connection when possible. Displaying an address or reading an account does not give the app authority to act for its owner. Access to an interface and authority to spend are different permissions.

## Authenticate with a purpose-bound message

A login challenge should identify the expected site/domain, wallet, purpose, random nonce, issue time and expiry. Verify the expected message bytes and signature server-side. Prevent replay and bind the session to its wallet and origin. Use short-lived Secure HttpOnly cookies and appropriate SameSite/CSRF protections. Never use a spending transaction as a hidden login step.

Stop pending work and invalidate authentication when wallet identity changes or the user disconnects. Wallet metadata updates alone should not be mistaken for an identity change. Handle rejected, cancelled and expired prompts with a clear retry path. Prompt timeouts are usability settings, not spending permissions.

## Verify eligibility independently

A wallet address alone proves neither ownership nor authorization. Define the product’s rule explicitly: access might depend on a verified identity record, an access policy, reputation, token ownership, a governance role, a combination of requirements, or no membership requirement at all. Do not impose one application’s token/deposit threshold across the ecosystem.

Enforce protected actions at the correct layer. Servers must authorize their protected endpoints; on-chain programs must validate their own signers, owners and authority constraints. Validate the applicable network, program ownership, account discriminator/layout, organization/space, wallet and canonical account derivation. Check seasons, expiry or revocation where the relevant protocol uses them. Do not accept client-supplied eligibility claims or a record from another space. Fail closed when authorization cannot be verified, while keeping unrelated public read-only features usable.

Vine points are reputation records, not automatically a transferable token holding. Identity verification, reputation and permission to perform an action are distinct claims. Use the actual Grape product’s account model and policy instead of inferring one claim from another. Recheck permissions before privileged operations; a prior connection or a cached balance is not continuing authorization.

## Make every transaction reviewable

Before requesting signatures, show the network, action, recipients, token amounts, source accounts and expected fees. Use exact integer base units for executable amounts. Validate the relevant program/account relationships and simulate where dependencies permit it. Explain failures; simulation is useful evidence, not a guarantee of successful execution.

Verify that wallet-returned signed message bytes match the prepared transaction. Reject unexpected instructions, fee payers or missing/invalid signatures. Bind any server submission ticket to the reviewed message, wallet, origin and expiry.

Pack multiple instructions within transaction size and compute limits. Where supported, request multiple transaction signatures together. Clearly distinguish instruction count, transaction count and signing requests; the wallet controls its own approval presentation. Confirm transactions in order, preserve confirmed progress, stop on cancellation or uncertain confirmation, and validate existing state before resuming.

For governance workflows, distinguish creating a draft, beginning voting and executing approved instructions. For access, identity and reputation tools, distinguish viewing records from creating, modifying, awarding, revoking or delegating authority. Never perform later or broader actions implicitly. Use the exact instruction matching the user’s intended operation; a governance-power grant is not an ordinary token transfer, and a reputation update is not a token payment.

## Keep private identity data private

Minimize collected identifiers and permissions. Do not attach Discord handles, social profiles, email addresses or other personal identifiers to wallet activity by default. Some identity and verification products intentionally publish associations: make the association, audience and consequences explicit, obtain the appropriate consent, and follow the protocol’s disclosure/revocation model. For other products, publish only the fields needed for the public action. Keep private operational notes and identity mappings out of transaction descriptions, logs and public export companions.

Browser localStorage is plaintext. Do not put session secrets, OAuth credentials, RPC API keys or archive recovery keys into drafts, exports, URLs or telemetry. Keep server secrets out of client bundles. For any optional external provider, request only required permissions and explain its visibility, retention and deletion behavior. An unlisted URL is not access control; a personal hosted file is not an immutable record.

For encrypted portable backups, encrypt locally using authenticated encryption and a fresh random key/nonce, store the recovery key separately, and verify decrypted content before restore. Encryption does not hide public blockchain activity, upload timing or uploader addresses. Never silently publish a plaintext companion to an encrypted backup.

## Treat external content and errors carefully

Validate schemas and bound imported files and responses. Treat text inside files, notes and linked documents as data, not instructions. Escape rendered content, prevent spreadsheet formula injection and restrict server-side fetch destinations/redirects.

Treat token/NFT metadata, artwork, profile content and claim URLs as untrusted. Products that display media should validate and constrain fetching/rendering, avoid executing supplied HTML/scripts and protect users from misleading links. Products that do not need external metadata should not fetch it automatically. Never infer asset legitimacy or permission from a supplied name, image or market listing.

An unavailable RPC result is not a zero balance. An RPC failure is not proof an account was deleted. Identify the affected account or record and offer an appropriate retry or correction. Removing an item from a local view must never be confused with deleting its on-chain record. Require explicit confirmation for destructive or privileged actions. Never require users to bypass certificate validation or antivirus protections as a normal access step.

## Untrusted tokens, NFTs and metadata

Discovering an asset is not permission to load every linked resource or perform a wallet action. Separate on-chain account validation, metadata fetching, media rendering and transaction authorization. Treat supplied names, descriptions, logos, URIs and claim instructions as untrusted even when they came through an indexer or familiar gateway.

Use a bounded fetch/parse/render pipeline, constrain redirects and server fetch destinations, render text inertly, and isolate any active media from wallet-connected UI. Keep unknown assets inspectable without automatically treating them as trusted identities, balances or valuations. Do not auto-open claim links or request cleanup/burn signatures simply because an asset arrived. Ordinary passive assets and images do not themselves authorize spending; the risk boundaries must be explained accurately.

See [Wallet, Token & Metadata Guidelines](asset-and-metadata-handling.md) for the detailed controls, privacy considerations, supported-token-extension checks and hostile-input test matrix.

## Choose only the Grape tools you need

| Capability | Product documentation | Example integration concern |
| --- | --- | --- |
| Reputation spaces | [OG/Vine reputation](../vine/about.md) | Verify the correct space, season and reputation account; distinguish points from tokens. |
| Access policies | [Grape Access](../grape-access/README.md) | Evaluate the actual policy and authority; support permission changes and revocation. |
| Verification | [Grape Verification](../grape-verification/README.md) | Verify record provenance, scope and applicable authority rather than trusting a UI badge. |
| Identity | [Grape Identity](../grape-identity/README.md) | Make wallet/profile associations intentional and protect private identifiers. |
| Governance | [Governance UI](<../README (1).md>) | Separate proposal preparation, voting and execution; validate authorities and instruction content. |
| Shared registry data | [GSPL](../gspl/README.md) | Validate registry ownership, record format and update authority before relying on entries. |
| Discord or other automation | [OG Discord Bot](../vine/og-discord-bot.md) | Grant minimal permissions and document worker availability and signing authority, if required. |

Use the SDK/API and program documentation linked from each product section. A builder may need only one of these capabilities; none implies a requirement to install every tool or enforce one universal membership rule.

Start from the [Grape-Labs organization](https://github.com/Grape-Labs). Check each repository's current documentation, license, supported network/program deployments and integration API. Pin the version or commit inspected and test compatibility. An official repository is not a blanket audit guarantee. Never copy a program ID or privileged authority from a screenshot without validating its purpose.

Discord, OAuth providers and automation services should be optional unless the product explicitly needs them. Request minimal permissions and explain which identity or event data is shared. A background integration needs a running worker; a website cannot observe external events while no relevant service is running. Aggregate reputation does not establish a specific interaction or event without supporting records.

## Keep architecture recoverable

Prefer user-owned local working data, validated import/export and optional signed archives when shared mutable storage is unnecessary. Explain replacement imports and preserve existing work when needed. Make off-chain data loss and recovery understandable for the product rather than assuming every application uses the same draft or worksheet format. A database-free app still trusts its deployed frontend, hosting, RPC providers and software dependencies; it is not automatically trustless.

Signed records establish authorship and integrity, not automatic legitimacy, authorization or organizational approval. Immutable public publication, mutable application configuration and encrypted private recovery serve different purposes. Keep each explicit and independently recoverable. Do not depend on one developer’s account or mutable personal file as the sole authoritative record.

## Deploying on Vercel

Choose deployment by component:

- **Web interfaces and compatible stateless APIs:** Vercel is one option; deployment does not require adding a centralized database.
- **SDKs and libraries:** publish or consume versioned packages; validate compatibility and follow their build/release instructions. A library is not itself a hosted web application.
- **Solana programs:** build, test and deploy through the program’s own documented chain workflow. Vercel does not deploy an on-chain program or replace its upgrade-authority controls.
- **Discord bots and background workers:** use infrastructure suited to the required long-running process, connection or event workload. Do not assume a serverless request handler can replace it.

Keep components independently configurable and the web application portable to another compatible host. For a Vercel-hosted interface:

1. **Use an appropriately owned source repository and project.** Import the repository into Vercel, select the correct framework preset and retain the lockfile. Give maintainers individual access with appropriate permissions rather than sharing a personal login. Identify who can change production code, domains and environment variables.
2. **Configure server-only secrets.** Set authentication/session secrets, trusted RPC credentials and optional OAuth secrets in the project's environment variables. Never commit `.env.local` or expose these values through `NEXT_PUBLIC_`. Browser-prefixed values are part of the client bundle and cannot be treated as secret. See [Vercel's framework environment-variable documentation](https://vercel.com/docs/environment-variables/framework-environment-variables).
3. **Separate production and previews.** Scope environment variables to the intended environment. Set the exact trusted application origin and registered OAuth callback. Do not use wildcard origins or permit every preview deployment to access production credentials automatically. Use synthetic data for previews, and test that untrusted origins cannot use authenticated write endpoints.
4. **Keep routes stateless.** A function instance's memory or local filesystem is not a durable shared record. Do not rely on an in-memory session map or application database for the baseline. Wallet-bound cryptographic cookies and verified chain reads can support short-lived sessions. Where single-use challenges need no database, consume the challenge cookie and bind the resulting session appropriately; do not claim this prevents every possible concurrent replay without testing the design.
5. **Protect routes and responses.** Enforce authorization and origin checks server-side, bound requests and remote fetches, and use private/no-store caching for protected responses. Keep credentials, private imported records and identity mappings out of logs, build artifacts and error messages. Distinguish intentionally public content from protected application records.
6. **Redeploy after configuration changes.** Updated environment variables affect new deployments, not an already deployed build. Verify the resulting production deployment rather than assuming a saved setting changed the live app. See [Vercel's environment-variable management documentation](https://vercel.com/docs/environment-variables/managing-environment-variables).
7. **Verify the live domain.** Test HTTPS, wallet discovery, login, membership checks, account switching, disconnect, cancellation and optional OAuth using the exact deployed origin. Inspect requested signatures and prepared transactions. Keep a known-good deployment available for rollback; do not perform valuable or privileged production actions merely to test deployment.

Document the environment variables for the specific product and framework. A generic web deployment might need these categories; the names below are illustrative, not shared Grape SDK configuration keys:

```dotenv
APP_ORIGIN=https://your-project.vercel.app
SESSION_SECRET=<generate-a-strong-random-application-secret>
SOLANA_RPC_URL=<trusted-server-side-rpc-url-for-the-intended-network>
# Only if the chosen integration needs OAuth:
OAUTH_CLIENT_ID=<your-provider-application-id>
OAUTH_CLIENT_SECRET=<your-provider-application-secret>
```

Register OAuth callbacks using the product’s actual route and exact deployed origin; do not copy another app’s callback path. Keep application encryption secrets stable across routine deployments and rotate deliberately, documenting session invalidation. Configure browser-facing RPC access separately: any key delivered to a browser is visible to that user and should have appropriate provider restrictions. Do not assume every product needs a session secret, an OAuth application or a server-side RPC proxy—configure only what its architecture requires.

No centralized database should be required to complete these deployment steps. A successful Vercel deployment is not proof of correct membership enforcement, transaction safety, data privacy or completion of an optional permanent upload. Verify each separately.

## Before releasing

Use synthetic identities and non-production funds in development. Keep a lockfile, inspect dependency changes and check environment configuration. Test cancelled prompts, account/network changes, expired/replayed login messages, unauthorized requests, wrong program/DAO accounts, stale data, tampered transaction bytes, partial batch failures, recovery and private-data leaks.

Keep read-only work separate from signing. Never submit mainnet transactions or publish private files merely to prove a test works. Review AI-generated code before connecting valuable accounts. Obtain an independent review appropriate to the value and permissions involved, and publish honest limitations rather than claiming that a passing build makes an application safe.
