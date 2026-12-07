# Alert Snapshot for TradingView

Put a picture's worth of data into a TradingView alert.

Alert Snapshot is a small Pine Script block (about 40 lines) that you paste into your own script.
When your alert fires, the message carries the last 80 candles, up to two of your own indicator lines
and your signal markers as one JSON object. Any receiver can redraw the chart from it.
No screenshots, no headless browser, no TradingView login shared with anyone.

```
MA cross up
{"sa":1,"sym":"OANDA:XAUUSD","tf":"1","t":1794529500000,"dt":60000,"side":"buy",
 "msg":"Fast MA crossed above Slow MA",
 "o":[...80 values...],"h":[...],"l":[...],"c":[...],
 "lines":{"Fast MA":[...],"Slow MA":[...]},
 "marks":[{"ago":0,"d":"up","text":"LONG"},{"ago":37,"d":"down","text":"SHORT"}]}
```

## Why

An alert tells you that something happened. To see why, you open the chart. Screenshot bots solve this
by logging a browser into TradingView and capturing the layout, which is slow, needs a server and needs
your session. This block takes the other route: the script already knows the candles and its own lines,
so it sends them.

## Use it

1. Open `alert_snapshot_demo.pine` and copy the **SNAPSHOT BLOCK** into your script, below your logic.
2. Edit the three marked lines so they point at your series:
   ```pine
   float  snapL1 = fastMA                 // your line 1 (or na)
   float  snapL2 = slowMA                 // your line 2 (or na)
   string SNAP_NAMES = "Fast MA|Slow MA"  // names shown in the legend
   ```
3. Where your signal fires:
   ```pine
   if longSignal
       snapMark(true, "LONG")
       alert("MA cross up\n" + snapJson("buy", "Fast MA crossed above Slow MA"), alert.freq_once_per_bar_close)
   ```
4. In TradingView create an alert on the script, choose **Any alert() function call**, and put your
   receiver's address in **Webhook URL**. Leave the Message field alone: the JSON comes from `alert()`.

Webhook alerts need a paid TradingView plan and two-factor login on the TradingView account.

## Message format (version 1)

Your own text comes first. The JSON object starts at `{"sa":` and runs to the end of the message.

| field | type | meaning |
|---|---|---|
| `sa` | number | format version, always `1` |
| `sym` | string | ticker id, for example `OANDA:XAUUSD` |
| `tf` | string | chart timeframe as TradingView reports it (`1`, `15`, `240`, `D`) |
| `t` | number | open time of the last bar, milliseconds since epoch |
| `dt` | number | bar length in milliseconds |
| `side` | string | `buy` or `sell` (free text, your choice) |
| `msg` | string | your short note; must not contain double quotes |
| `o` `h` `l` `c` | number[] | candles, oldest first, all the same length |
| `lines` | object | your series by name, each the same length as the candles |
| `marks` | object[] | `ago` = bars back from the last bar, `d` = `up` / `down`, `text` = label |

Parsing notes:

- Values that do not exist yet arrive as `NaN`. Replace `NaN` with `null` before `JSON.parse`.
- A typical message is about 4,500 characters. TradingView allows far more for `alert()` text, but the
  Message field of the alert dialog is much shorter, so do not paste the JSON there.
- Array text looks like `[1.5, 2.5]`; that is valid JSON.

Minimal receiver logic, in words: find `{"sa":`, fix `NaN`, parse, check `sa === 1` and that all arrays
have the same length, then draw candles, one polyline per entry in `lines`, and a triangle with a label
for each mark at index `length - 1 - ago`.

## What you can do with this

- **Build your own receiver.** The format is all you need. Draw the chart with any plotting library and
  send it wherever you like.
- **Log your signals with context.** Store the payload and you can replay what your script saw at each
  alert, without re-running the script.
- **Use a hosted receiver.** We run one: [Your Own Strategy](https://stock-advisor.ai/my-strategy?src=gh_readme).
  You get a private webhook address, connect Telegram, and the alert arrives as text followed by the
  chart drawn from this payload. The Free plan delivers 2 alerts a day to Telegram. Paid plans
  (39 and 99 USD a month) raise the daily limit to 50 and 150 and add Discord and WhatsApp.
  WhatsApp can only deliver for 24 hours after your last message to the service, which is a WhatsApp
  rule. The hosted service delivers alerts; it does not rate your strategy, give advice or place orders.

Honest scope: this repository contains the Pine block and the format. It does not contain a server.

## Limits

- Works only in scripts you can edit. For a closed script you do not own, ask the author to add the block.
- Two lines and up to 20 recent markers in this version. No fills, boxes, labels or tables.
- The picture is a redraw from data, not a pixel copy of your TradingView layout.
- One snapshot per bar close per alert call.

## Example

`example_payload.json` holds one complete payload so you can test a receiver without TradingView.

## License

MPL-2.0, the same license TradingView applies to open scripts by default. See `LICENSE`.

## Disclaimer

This is a data format and a code sample. It is not trading advice, and the moving-average demo is not a
trading system.

Made by the team behind [stock-advisor.ai](https://stock-advisor.ai/my-strategy?src=gh_readme_footer).
