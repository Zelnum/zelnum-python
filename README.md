# ZelNum — Official Python SDK for Phone Number Validation

[![Website](https://img.shields.io/badge/website-zelnum.com-blue)](https://zelnum.com)
[![PyPI version](https://img.shields.io/pypi/v/zelnum.svg)](https://pypi.org/project/zelnum/)

ZelNum is a pay-as-you-go phone number validation platform — no monthly
subscription; you pay per check from a prepaid balance. It covers bulk and
realtime checks across six core protocols: WhatsApp, Telegram, iMessage, RCS,
VoIP line-type detection, and HLR carrier lookup. This repository is the
official Python SDK and CLI for the ZelNum phone validation REST API, and the
same catalogue is available to AI agents through ZelNum's hosted
[MCP server](https://docs.zelnum.com/mcp/).

These checks do not, by themselves, prove identity, consent to contact, or
email deliverability.

To use the SDK, [create an account](https://zelnum.com) and grab an API key —
the full API reference lives at [docs.zelnum.com](https://docs.zelnum.com).

## Six core protocols at a glance

| Protocol | Supported modes | Core fields returned | Min batch | Docs |
| --- | --- | --- | --- | --- |
| [WhatsApp number check](https://zelnum.com/whatsapp-number-checker/) | Realtime (single) + Bulk (`waValid`) | WhatsApp registration status (registered / not registered / unknown), E.164-normalized number, format status, duplicate state | 1,000 | [Realtime API docs](https://docs.zelnum.com/realtime/) |
| [Telegram number check](https://zelnum.com/telegram-number-checker/) | Realtime (single) + Bulk (`tgValid`) | Telegram registration status, normalized number, format status, duplicate state | 1,000 | [Realtime API docs](https://docs.zelnum.com/realtime/) |
| [iMessage check](https://zelnum.com/imessage-checker/) | Bulk (`imessageValid`) | iMessage registration on Apple's network (blue-bubble vs carrier SMS fallback), normalized number | 2,000 | [Bulk API docs](https://docs.zelnum.com/async-detection/) |
| [RCS capability check](https://zelnum.com/rcs-checker/) | Bulk (`rcsValid`) | RCS support (can the line use Rich Communication Services), normalized number | 1,000 | [Bulk API docs](https://docs.zelnum.com/async-detection/) |
| [VoIP / line-type detection](https://zelnum.com/voip-checker/) | Bulk (`hlr-lookup` line-type workflow) | VoIP vs mobile vs landline classification, serving carrier, country, line type | 2,000 | [Bulk products](https://docs.zelnum.com/async-detection/products/) |
| [HLR carrier lookup](https://zelnum.com/hlr-lookup/) | Bulk (`hlr-lookup`) | Network status (valid/invalid), serving carrier with MCC/MNC, country, line type, post-MNP porting state | 2,000 | [Bulk API docs](https://docs.zelnum.com/async-detection/) |

Realtime checks quote first and run against 1–10 numeric product IDs in one
request; bulk tasks are submitted by product slug. The live catalogue at
[docs.zelnum.com/products/](https://docs.zelnum.com/products/) is the source
of truth — product IDs, slugs, minimums, and availability can change.

## Installation and account setup

Requires Python 3.9+.

```bash
python -m pip install zelnum
```

1. Create an account or sign in at [zelnum.com](https://zelnum.com).
2. Open **API Center**, create an API key, and copy it when shown. Keep the secret
   outside source code and logs. See [authentication](https://docs.zelnum.com/authentication/).
3. Configure the environment variable below. Billable checks need sufficient
   account balance; see [ZelNum pricing](https://zelnum.com/pricing/).
4. List the current products and select the right mode and series — see the
   note above on catalogue changes.

```bash
export ZELNUM_API_KEY="YOUR_API_KEY"
zelnum products
zelnum balance
```

In PowerShell use `$env:ZELNUM_API_KEY="YOUR_API_KEY"`.
`zelnum products` also works without an API key. Never publish your real key.

```python
import os
from zelnum import Zelnum

with Zelnum(os.environ["ZELNUM_API_KEY"]) as client:
    for product in client.list_products()["data"]:
        print(product["id"], product["slug"], product["mode"],
              product["series"], product.get("min_phones"))
```

## Supported modes

| Mode | Phone and email support | Product selector | Operations |
| --- | --- | --- | --- |
| Realtime | Both, through `series="phone"` or `"email"` | 1–10 unique numeric IDs with `mode="realtime"` and matching series | Quote and check one identifier |
| Bulk | Both; series is determined by the product | One slug with `mode="async"` | Quote, submit a list or file, poll, get result metadata, download |

For phone bulk tasks, supply an ISO two-letter `country`, for example `US`.
For email products, omit `country`. The API field `phones` also holds email
addresses when an email product is selected. Respect the product's `min_phones`.

## Realtime: quote, then execute

Choose a realtime product ID from the catalogue and set `ZELNUM_PRODUCT_ID`.
For example, the [WhatsApp number check](https://zelnum.com/whatsapp-number-checker/)
is realtime product `#47` and the
[Telegram number check](https://zelnum.com/telegram-number-checker/) is `#50`;
see all IDs on the [realtime products](https://docs.zelnum.com/realtime-products/)
page or via `client.list_products()`. For the hosted realtime
[phone validation API](https://zelnum.com/phone-validation-api/) as a whole,
start from that page.
Set `ZELNUM_IDENTIFIER` to a phone number you are authorized to check.
Set `ZELNUM_IDEMPOTENCY_KEY` to a unique identifier for this logical request,
and save it before sending. The following example **executes a billable check**.

```python
import os
from zelnum import Zelnum

with Zelnum(os.environ["ZELNUM_API_KEY"]) as client:
    identifier = os.environ["ZELNUM_IDENTIFIER"]
    product_ids = [int(os.environ["ZELNUM_PRODUCT_ID"])]
    quote = client.quote_realtime(identifier, product_ids, country="US")["quote"]
    print("Quoted total:", quote["total"], quote["currency"])
    result = client.check_realtime(
        identifier, product_ids, country="US",
        idempotency_key=os.environ["ZELNUM_IDEMPOTENCY_KEY"],
        quote_token=quote["quote_token"], quoted_total=quote["total"],
    )
    print(result)
```

For email, use an email realtime product and email identifier, pass
`series="email"` to **both** methods, and omit `country`.
Quote responses wrap the payload in an outer `{"quote": {...}}` object.
Quotes expire, and execution must replay the same input — pass `quote_token`
and `quoted_total` together exactly as quoted.

In a repository checkout, the [quickstart example](https://github.com/Zelnum/zelnum-python/blob/main/examples/quickstart.py)
validates the chosen products and only quotes unless `--execute` is supplied:

```bash
python examples/quickstart.py "$ZELNUM_IDENTIFIER" --products "$ZELNUM_PRODUCT_ID" --country US
# This second command is billable:
python examples/quickstart.py "$ZELNUM_IDENTIFIER" --products "$ZELNUM_PRODUCT_ID" --country US --execute --idempotency-key "$ZELNUM_IDEMPOTENCY_KEY"
```

## Bulk: lists, files, polling and downloads

Prepare a UTF-8 text file with one real identifier per line (no header), meeting
the selected product's minimum (per-product values are in the table above).
Set `ZELNUM_BULK_PRODUCT` to its async slug. The phone-protocol slugs map
one-to-one to the protocols in that table: `waValid`
([WhatsApp](https://zelnum.com/whatsapp-number-checker/)), `tgValid`
([Telegram](https://zelnum.com/telegram-number-checker/)), `imessageValid`
([iMessage](https://zelnum.com/imessage-checker/)), `rcsValid`
([RCS](https://zelnum.com/rcs-checker/)), and `hlr-lookup`
([HLR carrier lookup](https://zelnum.com/hlr-lookup/)).
Note that `hlr-lookup` is also the line-type workflow behind the
[bulk VoIP checker](https://zelnum.com/voip-checker/).
The [bulk example](https://github.com/Zelnum/zelnum-python/blob/main/examples/bulk.py)
supports phone and email lists, validates the product, and quotes first:

```bash
python examples/bulk.py identifiers.txt --product "$ZELNUM_BULK_PRODUCT" --country US
# Billable submission; polls for up to 5 minutes and downloads the result:
python examples/bulk.py identifiers.txt --product "$ZELNUM_BULK_PRODUCT" --country US --execute --idempotency-key "$ZELNUM_IDEMPOTENCY_KEY" --output result.zip
```

For email lists, select an email async product and omit `--country`; the
`phones` field holds email addresses for email validation products.
A polling timeout does **not** cancel the task: save the printed task ID and
resume with `zelnum task TASK_ID`, then `zelnum download TASK_ID -o result.zip`.
Do not submit a new task just because waiting stopped.

The equivalent SDK calls are:

```python
import os
from pathlib import Path
from zelnum import Zelnum

identifiers = [s.strip() for s in Path("identifiers.txt").read_text(encoding="utf-8-sig").splitlines() if s.strip()]
product = os.environ["ZELNUM_BULK_PRODUCT"]
with Zelnum(os.environ["ZELNUM_API_KEY"]) as client:
    quote = client.quote_bulk(product, identifiers, country="US")["quote"]
    task = client.create_bulk_task(
        product, identifiers, country="US",
        idempotency_key=os.environ["ZELNUM_IDEMPOTENCY_KEY"],
        quote_token=quote["quote_token"], quoted_total=quote["total"],
    )
    print(task["task_id"])
```

Bulk **quotes** accept at most 10,000 identifiers; this is not the general
submission limit. For larger lists use `create_bulk_task_from_file(product,
"identifiers.txt", country="US", idempotency_key=saved_key)` with values you
selected above. Uploads are billable, subject to current file/product limits,
and do not support the quote-token parameters. Check the
[API reference](https://docs.zelnum.com) and the
[OpenAPI spec](https://docs.zelnum.com/openapi/) before large submissions.
`get_task_status(task_id)` reports progress; `get_task_result(task_id)` returns
result metadata, not the result rows. `download_task_result(task_id)` returns
bytes and holds the entire download in memory.

## MCP server: use ZelNum from AI agents

ZelNum hosts a public [Model Context Protocol](https://docs.zelnum.com/mcp/)
server at `https://mcp.zelnum.com/mcp` (Streamable HTTP). Any MCP-compatible
client — Claude, Cursor, or an IDE coding agent — can list products, check
balances and prices, run lookups, and retrieve results with the same API key
and the same prepaid balance. No local packages are required.

Available tools:

- Free: `list_products`, `get_balance`, `quote_realtime_check` (price quote)
- Billable (quote-first): `check_realtime`, `create_bulk_task` — they return a
  signed `quote_token` and only charge when the call is repeated with
  `confirmed=true`
- Task tracking: `get_task_status`, `get_task_result`

To connect: 1) paste the config below into your MCP client, 2) replace
`YOUR_KEY_HERE` with your ZelNum API key, 3) ask your agent to list your
ZelNum products to verify the connection. Full guide and example prompts:
[docs.zelnum.com/mcp/](https://docs.zelnum.com/mcp/).

```json
{
  "mcpServers": {
    "zelnum": {
      "url": "https://mcp.zelnum.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY_HERE" }
    }
  }
}
```

## Retry safety and error handling

The SDK generates a new UUID when you omit `idempotency_key` on a realtime,
bulk-list or bulk-file submission. **A new method call gets a new key.** To retry
after a timeout without accidentally creating another charge/task, reuse the
saved key and identical input, within the server's idempotency retention window.
Use a different key for a different logical request. The SDK does not retry
automatically. Check task/request state before retrying an ambiguous failure.

API/network failures inherit `ZelnumError`. Invalid local arguments raise
`ValueError`; local file failures raise `OSError`.

| Exception | Meaning |
| --- | --- |
| `AuthenticationError` | HTTP 401: invalid or revoked key |
| `InsufficientBalanceError` | HTTP 402: insufficient balance |
| `ValidationError` | HTTP 400/422: invalid input; inspect `errors` |
| `NotFoundError` | HTTP 404: missing resource |
| `ConflictError` | HTTP 409: conflict; inspect `code` before retrying |
| `RateLimitError` | HTTP 429: respect `retry_after` if supplied (seconds or HTTP date) |
| `ResultNotReadyError` | Known pending-result response: check task status and poll only if still running |
| `ResultExpiredError` | Result file expired: polling cannot restore it |
| `ResultUnavailableError` | Result missing/unavailable or an unrecognized result-metadata 422: inspect the failure before retrying |
| `ServerError` | HTTP 5xx: service failure; preserve your submission key |
| `NetworkError` | Timeout or connection failure; execution may already have occurred |
| `ProtocolError` | Unexpected redirect or malformed JSON response |

Read [API error codes](https://docs.zelnum.com/errors/) and
[rate limits](https://docs.zelnum.com/rate-limits/) for recovery guidance.
`ResultExpiredError` inherits from `ResultUnavailableError`, not from
`ResultNotReadyError`. The current API returns message-only result errors;
the SDK recognizes known messages and treats unknown ones as unavailable.
The bulk example downloads the complete response before creating the output
file, so network/API failures do not leave an empty file or overwrite one.
Use the client as a context manager. If you pass `http_client=httpx.Client(...)`,
you own that client's lifecycle; the SDK still applies its API URL, key and timeout.

## CLI

`zelnum --help` lists commands. The CLI supports realtime quoting/checking and
bulk status/download; submit bulk tasks through the Python SDK or bulk example.
For realtime retries, use `zelnum check ... --idempotency-key YOUR_SAVED_KEY`.
`zelnum api-key` retrieves masked metadata, not your secret key.

## Resources

**Platform and docs**

- [ZelNum phone validation platform — official website](https://zelnum.com)
- [API documentation](https://docs.zelnum.com)
- [Product catalogue (all modes, IDs and slugs)](https://docs.zelnum.com/products/)
- [OpenAPI spec](https://docs.zelnum.com/openapi/)
- [MCP server guide](https://docs.zelnum.com/mcp/)
- [Pricing](https://zelnum.com/pricing/)
- [Report an SDK issue](https://github.com/Zelnum/zelnum-python/issues)

**Protocols and products**

- [WhatsApp number checker](https://zelnum.com/whatsapp-number-checker/)
- [Bulk WhatsApp checker](https://zelnum.com/bulk-whatsapp-checker/)
- [Telegram number checker](https://zelnum.com/telegram-number-checker/)
- [iMessage checker](https://zelnum.com/imessage-checker/)
- [RCS checker](https://zelnum.com/rcs-checker/)
- [VoIP checker](https://zelnum.com/voip-checker/)
- [HLR lookup](https://zelnum.com/hlr-lookup/)
- [Carrier lookup](https://zelnum.com/carrier-lookup/)
- [Phone validation API](https://zelnum.com/phone-validation-api/)

**Use cases**

- [Lead screening](https://zelnum.com/lead-screening/)
- [Phone list cleaning](https://zelnum.com/phone-list-cleaning/)
- [Messaging app checker](https://zelnum.com/messaging-app-checker/)

## License

MIT — see [LICENSE](https://github.com/Zelnum/zelnum-python/blob/main/LICENSE).
