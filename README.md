# Vesta — Vestaboard Message Sender

A single-file Python CLI that sends a text message to a [Vestaboard](https://www.vestaboard.com/)
flip-disc display. It can talk to the board two ways:

- **Local API** — direct HTTP to the board on your LAN (fast, no internet).
- **Read/Write cloud API** — via Vestaboard's cloud (works off-LAN, rate limited).

By default it tries Local first and falls back to cloud (`auto` mode).

## Requirements

- Python 3.8+
- [`requests`](https://pypi.org/project/requests/) (`pip install -r requirements.txt`)

## Install

```bash
git clone https://github.com/ny4i/vesta.git
cd vesta
pip install -r requirements.txt
chmod +x vesta        # already executable in the repo
```

## Configuration

Vesta reads settings from `~/.vesta.cfg` (INI format). Environment variables
override the file. **No keys are stored in this repo** — you supply your own.

Create `~/.vesta.cfg`:

```ini
[vestaboard]
mode          = auto            ; auto | local | cloud
local_api_key = your-local-api-key
cloud_api_key = your-cloud-rw-key
host          = 192.168.1.50    ; your board's LAN IP or vestaboard.local
port          = 7000
```

Then lock it down (it holds secrets):

```bash
chmod 600 ~/.vesta.cfg
```

### Environment variables (override the config file)

| Variable | Overrides |
|---|---|
| `VESTABOARD_MODE` | `mode` |
| `VESTABOARD_LOCAL_API_KEY` | `local_api_key` |
| `VESTABOARD_CLOUD_API_KEY` | `cloud_api_key` |
| `VESTABOARD_HOST` | `host` |
| `VESTABOARD_PORT` | `port` |

> **Note:** the built-in default host is `192.168.42.30` and default port `7000`.
> Set `host`/`port` for your own board.

## Getting keys

**Local API key** — enable the Local API on the board, which emails you a
one-time *enablement token*. Put that token in `local_api_key`, then run:

```bash
./vesta --enable
```

This exchanges the token for the real Local API key and writes it back into
`~/.vesta.cfg` (preserving permissions). Enablement tokens are one-time; a 403
means it was already consumed — request a new one.

**Cloud Read/Write key** — create a Read/Write subscription for your board in
the Vestaboard developer portal and put the key in `cloud_api_key`.

## Usage

```bash
./vesta Hello, Tom
./vesta "The time is $(date +%H:%M)"
./vesta --mode local Good morning
./vesta --mode cloud Off-LAN message
./vesta -v Hello                 # verbose: prints request/response (keys redacted)
./vesta --help
```

## How it works

- Text is uppercased and mapped to Vestaboard character codes; unsupported
  characters become blanks (silently).
- Messages are greedy word-wrapped to the board width, then centered
  horizontally and vertically.
- The board geometry is a compile-time constant near the top of the script
  (`ROWS` × `COLS`, currently **3 × 15**). Change it there if your board differs.

### Limitations

- Words longer than the column width overflow and are truncated (no hyphenation).
- Lines beyond `ROWS` are dropped without warning.
- Cloud API is rate-limited to roughly 1 message per 15 seconds.

## License

See repository.
