# vAPI Holiday Experience Feedback — Mobile Shell & CLI Onboarding

## Environment
- Device: iPhone (iOS)
- Client: a-Shell (Python 3.13.1+) & Mobile Safari
- Service: Tasks / CLI / MCP

## Steps Taken
1. Accessed the vAPI Christmas bounty listing from mobile Safari and inspected CLI/MCP onboarding from iOS a-Shell.
2. Reviewed the on-chain entry flow on Base alongside the 533 existing submissions.

## Expected Result
- Lightweight HTTP/curl verification snippet for constrained mobile shells and paginated submission tracking with Base gas estimates.

## Actual Result
- CLI/MCP docs assume desktop Node/Python setups without a zero-dependency HTTP test path, and the Submissions list renders 530+ unpaginated wallet addresses without a wallet search filter or gas estimate before on-chain confirmation.

## Suggested Improvement
- Add a paginated/searchable Submissions list, an inline Base gas fee preview before Put entry on chain, and a minimal curl test example for mobile shell users.