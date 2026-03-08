# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] — 2026-03-08

### Added

- Initial release
- 13 service CLI templates: Meta Ads, Meta Social, Shopify (extended), Klaviyo, GA4, Gmail, Gorgias, Stripe, Twilio, QuickBooks, Sentry, Figma, Notion
- 5 native CLI auth flows: GitHub (`gh`), Vercel, Supabase, Shopify, Cloudflare (`wrangler`)
- Unified dashboard generator aggregating all connected services
- Custom CLI interactive questionnaire with agentic API research
- Shared utility module (`scripts/lib/`) with HTTP client, pagination, rate limiting, and output formatting
- Full endpoint registry with read/write classification
- Smoke test validation for every generated CLI
- MCP-aware service detection (skips CLI generation when MCP server exists)
