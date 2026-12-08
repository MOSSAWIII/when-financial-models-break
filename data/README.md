# Frozen local dataset

Core-v1 will support the one-session forecast in [the research plan](../docs/research-plan.txt). Acquire the dataset once, back up the original files and rebuild the analysis table offline. This specification precedes acquisition.

## Source and coverage

Use Yahoo Finance daily USD closing and adjusted closing prices for SPY and IEF, together with their distribution and split histories. Prefer an existing local export when its provenance and adjustment convention can be verified. Before acquiring fresh files, record the requested end session and the reason for choosing it. Use the earliest common history through that fixed endpoint, allowing the forecast models their stated warm-up periods. Record actual coverage, export access conditions and any exclusions in the manifest. If this source is unavailable, document and review a substitute before freezing the snapshot.

[Yahoo historical data](https://help.yahoo.com/kb/SLN2311.html) · [Adjusted-close definition](https://help.yahoo.com/kb/SLN28256.html)

## Return construction and timing

Keep the provider's original files byte-for-byte. For each symbol and session retain its identifier, local session date, currency, close and adjusted close. Preserve corporate-action ex-dates and amounts or split ratios. Build one row per scheduled common session from a versioned US exchange calendar, including early closes and exceptional closures. Record scheduled close in UTC. Distinguish actual observation availability from a modeled availability assumption in historical exports. Mark unverified historical availability explicitly.

For adjacent scheduled sessions, compute the simple return as adjusted close divided by the previous adjusted close minus one. This uses the provider's distribution adjustment once. Record returns as decimals. If an endpoint is missing or a price is invalid, preserve the row with its exclusion reason. A missing interior session invalidates both adjacent returns. Inspect duplicates and reconcile a sample of distribution dates against issuer records before freezing. Document material differences and their resolution.

## Local storage and manifest

| Path | Contents |
|---|---|
| `data/raw/core-v1/` | Original price, corporate-action and calendar inputs |
| `data/processed/core-v1/market.parquet` | Session-aligned closes, returns, timing fields and eligibility flags |
| `data/manifests/core-v1.json` | Tracked provenance record created at acquisition |

For each input, record relative path, SHA-256 of its original bytes, source locator, retrieval time in UTC, requested and actual coverage, instrument or calendar ID, currency where applicable, row count and use conditions. At the snapshot level record adjustment conventions, availability assumptions, excluded sessions, calendar version, transformation commit and output hash. Keep raw and derived market data local. Publish manifests subject to the applicable use conditions.

Accept the snapshot after verifying original hashes, rebuilding offline, reconciling row counts and checking the exclusion log. Preserve core-v1 when corrections arise and identify any replacement with a new snapshot ID. Set chronological evaluation boundaries separately, before inspecting outcome-oriented summaries.
