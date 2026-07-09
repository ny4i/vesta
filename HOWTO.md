# How to Run Vesta

## First-time setup

1. Install the dependency:
   ```bash
   pip install -r requirements.txt
   ```

2. Create `~/.vesta.cfg`:
   ```ini
   [vestaboard]
   mode          = auto
   local_api_key = your-local-api-key
   cloud_api_key = your-cloud-rw-key
   host          = 192.168.1.50
   port          = 7000
   ```
   ```bash
   chmod 600 ~/.vesta.cfg
   ```

3. If you only have the emailed **enablement token** (not the real Local API
   key yet), put the token in `local_api_key` and run:
   ```bash
   ./vesta --enable
   ```
   This swaps it for the real key and saves it back to `~/.vesta.cfg`.

## Running

```bash
./vesta Hello, Tom
./vesta Good morning!
./vesta "It's $(date +%l:%M%p)"
```

Force a specific path or see the wire traffic:

```bash
./vesta --mode local Hello      # Local API only
./vesta --mode cloud Hello      # Cloud API only
./vesta -v Hello                # verbose (keys redacted)
```

See `./vesta --help` for the full list.
