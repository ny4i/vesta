# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file Python CLI (`vesta`) that sends a text message to a Vestaboard flip-disc display. It supports two transports — the **Local API** (direct HTTP to the board on the LAN) and the **Read/Write cloud API** — with an `auto` mode that tries Local first and falls back to cloud. The script is meant to be invoked directly as `./vesta <message>`.

## Running

```bash
pip install -r requirements.txt    # requests only
./vesta Hello, Tom
./vesta "The time is $(date +%H:%M)"
./vesta --mode local Hello         # force Local API
./vesta --mode cloud Hello         # force cloud API
./vesta -v Hello                   # verbose request/response (keys redacted)
```

There is no build, no lint, and no test suite. A change is "tested" by running the script against the board (or by mocking `requests.post`).

## Configuration

Settings come from `~/.vesta.cfg` (INI, section `[vestaboard]`), with environment variables overriding the file. Keys: `mode`, `local_api_key`, `cloud_api_key`, `host`, `port`. Env overrides: `VESTABOARD_MODE`, `VESTABOARD_LOCAL_API_KEY`, `VESTABOARD_CLOUD_API_KEY`, `VESTABOARD_HOST`, `VESTABOARD_PORT`. **No keys are committed to this repo** — they live only in the user's `~/.vesta.cfg`.

`./vesta --enable` performs the one-time enablement handshake: it reads the emailed enablement token from `local_api_key`, POSTs it to `/local-api/enablement`, and writes the returned real Local API key back into `~/.vesta.cfg`.

## Architecture

The whole pipeline lives in `vesta`. Understanding the data flow matters more than the file layout:

1. **`load_config()`** — merges `~/.vesta.cfg` with env-var overrides into the module-level `CFG` dict.
2. **`text_to_codes(text)`** — maps each uppercased char to a Vestaboard code via the hardcoded `CHAR_MAP`. Unsupported chars become `0` (blank) silently. If you add characters, extend `CHAR_MAP` — codes come from the Vestaboard character set, not arbitrary.
3. **`create_board(message)`** — greedy word-wraps to `COLS` width, truncates to `ROWS`, then centers vertically (by row offset) and horizontally (by col offset per line). Returns a `ROWS`×`COLS` int matrix.
4. **`send_local(board, verbose)` / `send_cloud(board, verbose)`** — POST the matrix. Local sends the raw matrix to `http://{host}:{port}/local-api/message` with the `X-Vestaboard-Local-Api-Key` header. Cloud sends `{"characters": board}` to `https://cloud.vestaboard.com/` with the `X-Vestaboard-Token` header. Each returns `(ok, reason)`.
5. **`send_message(message, mode, verbose)`** — dispatches by mode; `auto` tries local then falls back to cloud.

Board dims (`ROWS=3`, `COLS=15`) are a compile-time constant near the top of the script. Change them there if the target board's geometry differs.

## Gotchas for future edits

- **Unsupported characters fail silently** (become blanks). If a user reports "my emoji / accented char didn't show up," that's why.
- **Message truncation is silent** past `ROWS` lines. Lines beyond `ROWS` are dropped without warning.
- **Long words are not hyphenated.** A word longer than `COLS` chars overflows its line because the wrap logic only splits on spaces; the overflow chars are then truncated by the `start_col + j < COLS` guard in `create_board`. Multi-line long-word handling requires changing the wrap logic — don't just widen the guard.
- **Local API false positive:** the device can return `2xx` with a `text/plain` body `"Local API is not enabled"` when the subsystem is off. `send_local` treats that body as failure; an empty `2xx` body IS success.
- **Default host is `192.168.42.30`** in the script. Set `host` in `~/.vesta.cfg` (or `VESTABOARD_HOST`) for your own board.
