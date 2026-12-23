# order

```
Order management: list, detail, buy, sell, cancel, replace, executions

Behavior adapts to your account's region automatically; you never pass a region. --action/--page/--limit apply only to US accounts.

Without a subcommand, lists today's orders (or historical with --history). Example: longbridge order Example: longbridge order --history --start 2024-01-01 --symbol TSLA.US Example: longbridge order detail 20240101-123456789 Example: longbridge order buy TSLA.US 100 --price 250.00 Example: longbridge order sell TSLA.US 100 --price 260.00 Example: longbridge order cancel 20240101-123456789 Example: longbridge order replace 20240101-123456789 --qty 200 --price 255.00 Example: longbridge order executions --history --start 2024-01-01

Usage: longbridge order [OPTIONS] [COMMAND]

Commands:
  detail      Full detail for a single order including charges and history
  executions  AP accounts only: today's trade executions (fills), or the full history with --history
  buy         Preview a buy order (dry run); add --execute <CODE> to place it
  sell        Preview a sell order (dry run); add --execute <CODE> to place it
  cancel      Preview cancelling a pending order (dry run); add --execute <CODE> to cancel it
  replace     Preview modifying a pending order (dry run); add --execute <CODE> to apply it
  help        Print this message or the help of the given subcommand(s)

Options:
      --history
          Return historical orders instead of today's (list mode only)

      --start <START>
          Filter start date/time (local YYYY-MM-DD, local "YYYY-MM-DD HH:MM", or RFC 3339)

      --end <END>
          Filter end date/time (local YYYY-MM-DD, local "YYYY-MM-DD HH:MM", or RFC 3339)

      --symbol <SYMBOL>
          Filter by symbol (e.g. TSLA.US)

      --action <DIRECTION>
          US accounts only: filter by direction (buy | sell). Ignored for AP accounts (the region is inferred from your account — do not pass it)

      --page <PAGE>
          US accounts only: page number (default: 1). Ignored for AP accounts (the region is inferred from your account — do not pass it)
          
          [default: 1]

      --limit <LIMIT>
          US accounts only: page size (default: 20). Ignored for AP accounts (the region is inferred from your account — do not pass it)
          
          [default: 20]

      --format <FORMAT>
          Output format: 'pretty' for human-readable, 'json' for AI agents and scripting
          
          [default: pretty]
          [possible values: table, json]

  -v, --verbose
          Print verbose request info (host, elapsed) to stderr, prefixed with `*` like curl -v

      --lang <LANG>
          Language for content fetched from longbridge.com: zh-CN or en. Defaults to system LANG env var, then en

      --schema
          Show response fields for this command and exit

  -h, --help
          Print help (see a summary with '-h')
```

## Placing, cancelling or modifying an order — MANDATORY

`order buy`, `order sell`, `order cancel`, `order replace` and every `grid`
write command preview by default. The first run reaches no exchange: it prints
the order for review, and ends with the exact command that would carry it out.

1. Run the command.
2. Show the preview to the user and ask them to confirm.
3. Only after they explicitly confirm, run the command the preview printed —
   verbatim.

Never assemble that second command yourself, and never reuse one across
different orders.

The confirmation code is single-use, expires 10 minutes after the preview, and is tied to that exact request — changing any field invalidates it. If the code is rejected or has expired, re-run the preview, show it to the user again and get a fresh confirmation.


## Time-condition orders (submit at a set time)

When the user wants an order sent later ("buy 700.HK at 09:30 tomorrow"), do not wait and place it then: add `--delayed-until`. The order is held (status `DelayedNotReported`) and submitted at that time.

```bash
longbridge order buy 700.HK 100 --price 400 --delayed-until 2026-12-16T09:30:00+08:00
longbridge order replace <ORDER_ID> --qty 100 --price 400 --delayed-until 2026-12-17T09:30:00+08:00   # move it
longbridge order replace <ORDER_ID> --qty 100 --price 400 --delayed-until clear                       # submit it now
```

- Pass an RFC3339 time **with the offset of the market the user means** (`+08:00` for Hong Kong, `-05:00` / `-04:00` for New York), or Unix seconds. A time without an offset is refused, so never guess UTC.
- It must be in the future and at most 90 days ahead.
- Order types: `LO`, `MO`, `LIT`, `MIT` (and `ELO` for Hong Kong); `LO` / `MO` elsewhere (crypto).
- `replace` with `--delayed-until` needs `--qty` and the order's price flags: `--price` for a limit order, `--trigger-price` for `MIT`, both for `LIT` (a market order needs neither). Pass the current values (from `order detail`) to change only the time; the API rejects the replace otherwise.
- A held order shows `DelayedNotReported` (`VarietiesNotReported` for `LIT` / `MIT`): it has not reached the exchange yet; do not tell the user it is waiting to fill. `0` keeps the time; `clear` (or `1`) submits it now.
- Buying power is checked when the order is placed, not when it is submitted: an order the account cannot pay for now is rejected now.
- The preview shows the time in UTC and on the clock it was written in; show the user the local one. The time is part of the confirmation code.
- Over MCP, the same parameter is `delayed_until` on `submit_order`, `submit_multileg_order` and `replace_order` (`"clear"` on replace, which also needs the order's `price` / `trigger_price`); the dry run adds `delayed_until_exchange_time`.


## Usage

```bash
# Run with JSON output for AI agents
longbridge order --format json

# See all options
longbridge order --help
```
