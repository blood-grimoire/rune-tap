<p align="center"><img src="assets/logo.png" alt="Rune Tap" width="280"></p>

# Rune Tap

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — it mends what it is handed, nothing else.

The clutch spell: light self-heal for bruised text. Datasets come back from foreign machines with CRLF endings, trailing whitespace, a stray BOM, blank-line runs, a missing final newline — Rune Tap restores them to a known-good state, and **nothing is silently rewritten: every mend is reported with its kind and count.**

```
tap: all
->  TAP mends=7 kinds=crlf:4,trailing_ws:1,blank_runs:1,final_newline:1
```

Ops: `bom` · `crlf` · `trailing_ws` · `blank_runs` · `final_newline` — or `all`. Unknown ops refuse the tap by name, exit 2. One honest note from the build: Blood's line engine always splits on CRLF or LF, so output endings are `\n` regardless — the `crlf` op governs whether that normalization is *counted and reported* as mends.

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **4/4**
- Cross-check: **80 randomized bruised texts** (mixed endings, BOMs, whitespace damage, blank runs) — mended text and mend reports match an independent Python implementation exactly
- The build caught a real language truth: `lines()` treats CRLF as a line ending, so the crlf mend lives at the byte level, before any line work

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
