# AGENTS.md

## Cursor Cloud specific instructions

### What this is
Single Python worker: `adcelltrigger.py`. A long-running daemon (no web server, no ports) that
polls a MySQL table `html_tracking` every 10s for rows with `status IS NULL`, loads each row's
`html_code` in headless Chromium (via `pyppeteer`) as a `data:text/html` page to fire embedded
tracking/conversion pixels, then sets `status = 2`. German comments + `adcell` DB name = the
AdCell affiliate-marketing network.

### Running it
- Python deps live in `.venv` (created by the update script). Run the worker with
  `.venv/bin/python adcelltrigger.py`. It loops forever; stop with Ctrl-C.
- There are no CLI args and no `.env`: all config is hardcoded in `DB_CONFIG` at the top of
  `adcelltrigger.py` (`host=202.61.192.15`, `user=adele`, `password=...`, `database=adcell`).
- `install.sh` only installs OS shared libs for Chromium; it does NOT install Python packages.

### Non-obvious caveats
- `install.sh` fails as-is on Ubuntu 24.04 because `libasound2` was renamed to `libasound2t64`.
  The intended Chromium system libraries are already baked into the base snapshot (installed with
  the `t64` name), so you do not need to run `install.sh`. If a required lib is ever missing,
  install `libasound2t64` (not `libasound2`).
- Chromium for `pyppeteer` is downloaded to `~/.local/share/pyppeteer` by `pyppeteer-install`
  (idempotent; baked into the snapshot). `pyppeteer==1.0.2` works on Python 3.12 here.
- When the worker's infinite loop is killed via SIGTERM/`timeout`, `pyppeteer`'s atexit handler can
  print `RuntimeError: This event loop is already running` during teardown. This is a harmless
  shutdown quirk, not a functional failure — the trigger + DB update complete before it.

### Database for local dev/testing (important)
- `DB_CONFIG['host']` is a hardcoded remote, production-looking IP (`202.61.192.15`) with committed
  credentials. Do NOT insert test rows against it: the worker would fire real affiliate tracking
  pixels. Do not modify the committed code to change the host.
- To test end-to-end safely and reproducibly, run a LOCAL MySQL and transparently route the
  hardcoded IP to it (unmodified code then hits local MySQL):
  1. `sudo service mysql start`
  2. Bind MySQL to all interfaces (drop-in `/etc/mysql/mysql.conf.d/zz-bind-all.cnf` with
     `[mysqld]\nbind-address = 0.0.0.0`) and restart, so the aliased IP is accepted.
  3. Alias the hardcoded IP onto loopback: `sudo ifconfig lo:0 202.61.192.15 netmask 255.255.255.255 up`.
     (`ip` is not installed here; use `ifconfig`. `iptables` is also not installed.)
  4. Create the DB user matching the committed creds:
     `CREATE USER 'adele'@'%' IDENTIFIED WITH mysql_native_password BY '<committed password>'; GRANT ALL ON *.* TO 'adele'@'%';` (and `'adele'@'localhost'`).
  These are per-boot, test-only network/service tweaks — keep them out of the update script.
- The worker auto-creates the `adcell` DB and `html_tracking` table on startup, so no migrations are
  needed. To exercise the trigger path, insert a row with `status = NULL` and a real `html_code`
  (e.g. an `<img>` pixel), run the worker, and confirm `status` flips to `2`.
