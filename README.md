# The Printer's Defence

A tiny Node.js program that writes the office printer's own first-person excuse — for jamming five minutes before the big deadline — as a single line to `entry.txt`.

## What it does

When run, `main.ts` writes one family-friendly line of plain English (133 characters, no brands, no links) to `entry.txt` inside the directory named by the `MAKEFUN_OUTPUT_DIR` environment variable. It creates that directory if needed, sets the output file to mode `0644`, and throws an error if `MAKEFUN_OUTPUT_DIR` is not set. It uses only the Node.js standard library.

## How to run

Requires Node.js 22.18 or newer (for native TypeScript execution).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/printer-defence-out node main.ts
cat /tmp/printer-defence-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).

[![make.fun bounty](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![rank](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/Nghyuu/printer-defence-entry-1/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![reward](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/Nghyuu/printer-defence-entry-1/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
