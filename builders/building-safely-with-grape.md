---
description: Practical wallet, privacy and integration guidelines for builders using Grape tools on Solana.
---

# Building safely with Grape

Connecting identifies a wallet. Signing a login message proves ownership. Verified on-chain records establish eligibility. Signing a transaction authorizes specific instructions. Keep these steps separate in code and in the user interface.

These guidelines draw on the Grape Treasury OPS implementation. They are an engineering baseline, not a security audit or a guarantee about any application, wallet or dependency.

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

## Before releasing

Use synthetic identities and non-production funds in development. Keep a lockfile, inspect dependency changes and check environment configuration. Test cancelled prompts, account/network changes, expired/replayed login messages, unauthorized requests, wrong program/DAO accounts, stale data, tampered transaction bytes, partial batch failures, recovery and private-data leaks.

Keep read-only work separate from signing. Never submit mainnet transactions or publish private files merely to prove a test works. Review AI-generated code before connecting valuable accounts. Obtain an independent review appropriate to the value and permissions involved, and publish honest limitations rather than claiming that a passing build makes an application safe.
