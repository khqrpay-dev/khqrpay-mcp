# Changelog

## 0.1.1 (2026-12-12)

- Corrected the payment and usage tool descriptions. The `late` flag appears on completed webhooks. Retrieval can show a monitoring gap.
- Updated Zod and the locked cross-spawn dependency to address published advisories.
- Added checks for the tool descriptions, version and built stdio server on Node.js 18 and 20.

## 0.1.0 (2026-11-19)

- First release: create_test_payment, simulate_test_payment, get_payment, list_payments, get_usage and check_webhook_signature, over stdio. Test keys do everything; live keys never create or change payments, and read only with KHQRPAY_MCP_LIVE_READS=1.
