# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3] - 2026-12-15

### Changed

- README: post-audit polish from three-way review (SEO / editing / linking)
  — brand casing unified to "ZelNum" in prose (code identifiers unchanged),
  per-product minimum batch sizes merged into the protocol table, redundant
  product-page links and duplicate catalogue disclaimers removed,
  "Realtime/Bulk API docs" anchor disambiguation, MCP tools grouped into
  free/billable/task-tracking bullets with a 3-step connect guide
- README: added deep links to the bulk WhatsApp checker, phone validation
  API, carrier lookup, OpenAPI spec, rate limits and use-case pages
  (lead screening, phone list cleaning, messaging app checker)
- Package metadata: description casing aligned with the ZelNum brand

## [0.1.2] - 2026-12-15

### Changed

- README: added a two-sentence entity definition (pay-as-you-go, six core
  protocols), a six-protocol reference table linking each protocol's product
  page and API docs with its supported modes and core returned fields, and
  protocol/product deep links in the realtime and bulk example sections
- README: added an MCP server section covering the hosted endpoint
  (`https://mcp.zelnum.com/mcp`), available tools and client configuration
- Package metadata: description and keywords now name the six protocols
  (WhatsApp, Telegram, iMessage, RCS, VoIP, HLR) and MCP for discovery

## [0.1.1] - 2026-09-28

### Changed

- Install section: dropped the pre-release note that told users to install from
  a repository checkout. `python -m pip install zelnum` is the supported path
  now that the package is published on PyPI.

## [0.1.0] - 2026-09-28

### Added

- Bulk submission idempotency keys and quote headers for JSON submissions
- Quote-first phone/email examples with bounded bulk polling
- Regression tests and release artifact/link validation

### Fixed

- Expired/missing result responses no longer raise `ResultNotReadyError`;
  exported `ResultExpiredError` and `ResultUnavailableError` preserve the distinction
- Bulk example waits for a successful download before creating the output file
- Nested quote response examples, unsafe retry claims and account setup instructions
- HTTP 422 validation errors, custom HTTP client authentication/URL/ownership
- CLI input/file error handling and explicit realtime idempotency keys
- Tag-triggered publishing; publish only tested and validated artifacts
- Malformed JSON/redirect responses now raise `ProtocolError`

### Initial functionality

- `Zelnum` client: `list_products`, `get_balance`, `get_api_key`
- Realtime: `check_realtime` (auto `Idempotency-Key`), `quote_realtime`
- Bulk: `create_bulk_task`, `create_bulk_task_from_file`, `quote_bulk`,
  `get_task_status`, `get_task_result`, `download_task_result`
- Typed exceptions per HTTP status (`ZelnumError` base)
- `zelnum` CLI (`balance`, `products`, `check`, `quote`, `task`, `download`)
- PyPI Trusted Publishing workflow
