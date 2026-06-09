# SentryGate CLI

The SentryGate command-line interface manages the gateway lifecycle: starting it
as a background daemon, stopping it, restarting it, checking status, validating
configuration, and reporting the version.

## Commands

| Command | Description |
|---------|-------------|
| `sentrygate start` | Validate the config and start the gateway in the **background** (daemon) |
| `sentrygate stop` | Stop the running background gateway |
| `sentrygate restart` | Gracefully stop the running instance, then start a fresh one |
| `sentrygate status` | Report whether a background gateway is running, with its PID |
| `sentrygate validate` | Validate the config file and exit (0 if valid) |
| `sentrygate version` | Print the version and exit |
| `sentrygate help` | Print usage |

### Options

| Option | Description |
|--------|-------------|
| `-c`, `--config <path>` | Path to the config file (default: `sentrygate.toml`) |
| `-v`, `--version` | Print the version and exit |
| `-h`, `--help` | Show usage |

### Internal flag

| Flag | Description |
|------|-------------|
| `--foreground` | Run the gateway in the foreground in the current process. Used internally by the background spawner and by process managers (systemd, Docker). Not intended for direct interactive use. |

## Usage examples

```sh
# Validate config
sentrygate validate
# [sentrygate] config 'sentrygate.toml' is valid: 1 service(s), port 8080

# Start in the background (daemon)
sentrygate start
# [sentrygate] started in background (pid 12345) using 'sentrygate.toml'

# Start with a custom config path
sentrygate start -c /etc/sentrygate/sentrygate.toml

# Check whether it is running
sentrygate status
# [sentrygate] running (pid 12345)

# Restart (graceful stop + start)
sentrygate restart

# Stop the background gateway
sentrygate stop
# [sentrygate] stopped (pid 12345)

# Print version
sentrygate version          # also: sentrygate --version, sentrygate -v
# sentrygate 2.0.0          # shows "sentrygate 2.0.0+tls" when built with -Dtls=true
```

## How background mode works

`start` (without `--foreground`) does the following:

1. Checks for an existing instance via the PID file. If a live process is found,
   it refuses to start and suggests `restart`. A stale PID file (from a crashed
   instance) is detected and removed automatically.
2. Validates the config up front so the user gets immediate feedback instead of a
   silently-dying background process.
3. Resolves its own executable path and spawns a detached copy of the binary with
   `start --config <path> --foreground` and ignored stdio (`stdin`/`stdout`/`stderr`).
4. Writes the child's PID to the PID file and returns immediately.

The spawned child runs `runGateway`, which loads the config, wires the middleware
pipeline, writes its own PID to the PID file, and runs the accept loop until it
receives a stop signal.

### PID file

- Default location: `sentrygate.pid` in the current working directory.
- Used by `stop`, `restart`, and `status` to locate the running process.
- Removed automatically on graceful shutdown and when a stale entry is detected.

### Stop behavior

- **POSIX:** sends `SIGTERM` for a graceful drain of in-flight requests.
- **Windows:** opens the process handle and terminates it.

`stop` and `restart` poll for up to 5 seconds for the process to exit before
cleaning up the PID file.

## Running under a process manager (production)

For production, run the gateway in the foreground under a supervisor (systemd,
Docker) so the supervisor handles lifecycle and restarts. Use the `--foreground`
flag to keep the process attached:

```ini
# /etc/systemd/system/sentrygate.service
[Unit]
Description=SentryGate API Gateway
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/sentrygate start -c /etc/sentrygate/sentrygate.toml --foreground
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now sentrygate
```

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (invalid config, already running on `start`, not running on `stop`, unknown command) |

---

# Changes made

This section documents the source changes that implemented the CLI above.

## New file: `src/core/daemon.core.zig`

Portable process / daemon management module. Provides:

- `FOREGROUND_FLAG` — the hidden `--foreground` flag constant.
- `DEFAULT_PID_FILE` — default PID file name (`sentrygate.pid`).
- `currentPid()` — portable current-process PID (`GetCurrentProcessId` on Windows,
  `getpid` on POSIX).
- `readPid()` / `writePid()` / `removePid()` — PID file read/write/delete.
- `isAlive(pid)` — checks whether a process is running (`OpenProcess` +
  `GetExitCodeProcess` on Windows; `kill(pid, 0)` on POSIX).
- `signalStop(pid)` — graceful stop (`SIGTERM` on POSIX, `TerminateProcess` on Windows).
- Windows externs declared locally (`OpenProcess`, `TerminateProcess`,
  `GetExitCodeProcess`) since they are not exposed by the std bindings.
- Unit tests for `currentPid`, `isAlive`.

## `src/main.zig`

- Reworked the CLI to add the `stop`, `restart`, `status`, and `version` commands.
- The original gateway-startup logic was extracted into `runGateway` — the
  foreground worker invoked when `--foreground` is present.
- `cmdStart` now spawns a detached background child (`std.process.spawn` with
  ignored stdio), writes the PID file, and detaches without waiting.
- Added `cmdStop`, `cmdRestart`, `cmdStatus`, `printVersion`, plus helpers
  `hasFlag`, `detach`, and `waitForExit` (uses `std.Io.sleep`).
- Imports `build_options` for the version string and the new `daemon` module.
- On Windows, the child handle is converted to a real PID via a local
  `GetProcessId` extern; process/thread handles are closed in `detach`.
- Updated `printUsage` to list all new commands and options.

## `build.zig`

- Added a `version` build option (`-Dversion=...`, default `2.0.0`) and exposed it
  through `build_options` so `--version` reports it.

## `src/app.zig`

- Registered the new `daemon` module in the test aggregator.

## `index.html`

- Updated the CLI reference, quick-start, and "running under a process manager"
  sections to document `start` (background), `stop`, `restart`, `status`, and
  `version`, plus the `--foreground` flag for systemd/Docker.
