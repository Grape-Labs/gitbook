---
description: Handling untrusted tokens, NFTs, metadata, media and links without giving content access to wallet authority.
---

# Wallet, Token & Metadata Guidelines

A token arriving in a wallet does not make its name, image, metadata or links trustworthy. Apply this boundary across Grape interfaces, indexers, SDKs and integrations: discovering an asset, displaying its content, trusting its identity and authorizing an action are separate decisions.

## Understand the separate risks

| Surface | Examples | Required boundary |
| --- | --- | --- |
| Identity and presentation | Fake symbols, copied logos, misleading collection names, deceptive claim messages | Identify assets by network and mint/account, not their marketing content. |
| Content and fetching | Tracking images, unsafe HTML, oversized files, redirects to internal services | Validate and constrain network requests, parsing and rendering. |
| Wallet authority | A fake claim, recovery or cleanup flow asking for transfers, delegation or authority changes | Independently build and inspect intended instructions; content never decides what gets signed. |

A passive unsolicited asset does not, simply by existing in a wallet, authorize a transfer of other funds. An ordinary image load is not itself a wallet signature. The risks include phishing, malicious application content, resource exhaustion, privacy leakage and exploitation of vulnerable software. Explain these accurately instead of implying that every unfamiliar NFT can automatically drain a wallet.

## Discover assets without trusting their presentation

- Validate network, token program, mint/account ownership and the appropriate asset/metadata record relationships. Different asset standards need their own decoders; do not assume one layout covers all NFTs.
- Treat a symbol, a logo, a market listing or a verified collection association as a limited claim, not proof that all linked content or proposed actions are safe. Show the mint/account in an inspectable form.
- Separate discovery from enrichment. A product that only needs balances need not fetch images, social links or external metadata. A gallery may need media, but it still needs a constrained rendering pipeline.
- Use placeholders, explicit loading controls or product-specific trust rules for unknown content. Do not silently include spam assets in trusted balances, app eligibility or valuation. An app's reviewed-asset list is a policy choice, not a universal declaration that other assets are malicious.
- Do not turn unsolicited asset descriptions into prominent claim buttons, urgent warnings or support instructions. Display supplied text as untrusted content.

## Fetch metadata through a bounded pipeline

Validate metadata JSON against the fields and types the feature actually uses. Limit document size, string/array lengths, nesting, response time and the number of related resources. Do not recursively crawl every URI in a metadata object. Restrict retries, concurrency and decompressed response sizes so a single wallet cannot trigger unbounded network or memory work.

Parse URLs with a real URL parser. Allow only the schemes the feature supports; do not pass through `javascript:`, `file:` or arbitrary `data:` content. Resolve supported IPFS/Arweave identifiers through deliberately configured gateways rather than treating every supplied string as a trusted browser URL. Content addressing can support integrity when checked; it does not certify that the content is harmless.

A server-side proxy must not become an arbitrary URL fetcher. Prefer fixed destinations and exact hostname allowlists where possible. Reject credentials in URLs and unexpected ports. Block loopback, private, link-local and other disallowed network destinations across IPv4/IPv6, including cloud-instance metadata services. Validate DNS results and ensure the actual connection uses a validated destination; revalidate every redirect or disable redirects. A hostname check alone does not stop DNS rebinding. Do not forward application cookies, authorization headers or internal credentials to asset hosts. These are standard [SSRF prevention concerns](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html).

Allowlisted gateways can still return attacker-controlled content. Validate the response rather than trusting its hostname, extension or declared content type. Cache bounded, validated results separately from user authentication; an allowlist is not a content sanitizer.

## Render content as data

Render names, descriptions and attributes using escaped text APIs. Do not feed metadata into raw HTML, script, CSS or template evaluation. If a feature truly requires formatted text, use a maintained sanitizer and separately validate URLs; framework escaping does not make arbitrary link destinations safe. Apply [context-appropriate output handling](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) to every path, including search results, tooltips, modals and exports.

Validate media formats and enforce byte, dimension, frame and decoding limits. Reject a response pretending to be an image when it is actually HTML or another unsupported format. Where appropriate, generate constrained raster thumbnails with a maintained decoder in an isolated processing environment. Re-encoding is risk reduction, not a guarantee against decoder vulnerabilities; keep the processing stack patched.

Never inject remote SVG markup into the application DOM. Do not treat SVG, HTML, animation URLs, external URLs, video or 3D assets as interchangeable with a simple raster thumbnail. If a product requires active or interactive content, isolate it from the wallet-connected application on an appropriate separate origin with restrictive sandbox/CSP policies. Do not share wallet APIs, authentication cookies, privileged parent-window access or unrestricted messaging. Do not combine permissive sandbox options that restore that access. Follow [browser isolation guidance](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) and review the specific viewer design.

Use a restrictive Content Security Policy, suitable content-type headers and `X-Content-Type-Options: nosniff`. Treat these as additional layers, not a replacement for validation, escaping or isolation. A generic media proxy that serves raw untrusted HTML under the main app origin defeats the intended boundary.

## Treat links and tracking as separate decisions

Show the actual destination domain for external actions. Make navigation deliberate; never auto-open links from asset descriptions. Validate schemes and URL structure, account for deceptive Unicode/control characters, and use appropriate opener/referrer protections. An outbound-link warning may help users, but is not a substitute for handling unsafe URLs.

Remote media requests can disclose the user's IP address, browser information and viewing time. Do not append wallet addresses, private identity records or access tokens to resource URLs. Direct loads, media proxies and gateways each have privacy tradeoffs; document which party sees the request. Do not claim that public blockchain data makes off-chain user tracking acceptable.

Metadata may be mutable, and even familiar hosts can change responses. Validate newly fetched content, expose provenance and invalidate caches appropriately. A previously displayed image is not permanent approval of every future response from its URL.

## Keep wallet actions independent of content

Never let metadata, an external page, an AI summary or a claim URL supply executable instructions without independent verification of the user's intended action. Do not sign transactions on page load, hover, image rendering or asset discovery. Keep any embedded viewer away from the trusted signing controls.

Reject instructions unrelated to the selected operation. Review all recipients, fees, account closures, delegate approvals, owner/authority changes and program IDs. Do not offer automatic burn/cleanup/claim actions merely because an unfamiliar asset arrived. An asset-handling flow can cost fees or change permissions; explain the actual operation and require explicit consent.

Inspect supported token extensions when constructing transfers or accepting tokens into programs. A transfer hook can add third-party program behavior and reject a transfer; it does not automatically inherit the sender's signing authority. A mint-level permanent delegate can authorize transfers or burns for that mint. Do not describe every Token-2022 asset as an ordinary SPL transfer. See Solana's [transfer-hook integration guidance](https://solana.com/developers/docs/tokens/extensions/transfer-hook-integration) and [permanent-delegate documentation](https://solana.com/developers/docs/tokens/extensions/permanent-delegate). If an extension or asset standard is unsupported, explain the limitation and stop rather than guessing how to transact.

## Test hostile inputs before release

Use synthetic fixtures and mocked fetchers; do not expose real users to malicious sites as a test.

| Test | Expected behavior |
| --- | --- |
| Metadata containing markup, scripts, deceptive names or bidi controls | Display inert, bounded text; no execution or misleading trusted badge. |
| Redirects or DNS changes toward disallowed networks | Block the request before connecting; never forward credentials. |
| HTML disguised as an image, unsafe SVG or active animation | Reject or route through a specifically reviewed isolated viewer. |
| Huge JSON, decompression expansion, excessive image dimensions or recursive resources | Abort within documented resource limits. |
| Fake claim/cleanup links and unrelated transfer or delegate instructions | No automatic navigation/signing; reject the mismatched action. |
| Missing metadata, unavailable hosts or unsupported extensions | Show a useful placeholder/error without inventing an asset identity, value or safe transfer path. |
| Changed wallet/network during a content or signing flow | Cancel obsolete privileged work; re-establish identity and intended operation. |

Apply the same checks to browser previews, server-side enrichment, thumbnails, notifications and downloaded reports. A single alternate rendering path can bypass an otherwise careful main screen. Document known limitations and review dependencies and viewers as they change.
