# agy-stats

Local telemetry, live quota tracking, and session analytics for **Google Antigravity** (`agy` CLI, ACP, and Desktop/IDE). Runs as a single-file Python 3.8+ stdlib script with a local web dashboard (`http://127.0.0.1:3872`), terminal reports (`agy stats`), and a zero-token `/stats` slash command.
<img width="1537" height="1765" alt="image" src="https://github.com/user-attachments/assets/ba6db85e-0ed1-451e-b490-1538fc1647ee" />

## Install

Requires **Python 3.8+** (standard library only, no root or `pip` packages). Verified on Linux (Bash, Zsh, Fish); macOS, WSL2, and Windows PowerShell support is included but untested.

Install `agy-stats` with your coding agent by pasting this prompt:

```text
Install agy-stats by following https://raw.githubusercontent.com/segfawlt/agy-stats/main/INSTALL.md:
1. Verify that Python 3.8+ is installed.
2. Ask me two preferences before installing:
   - Scope: "both" (/stats plugin + agy stats CLI) or "plugin-only" (~/.gemini/config/plugins/stats/ only).
   - Default /stats view: 5h, today, 24h, 7d, days, or web.
3. Download agy-stats, agy-stats.sha256, and agy-stats.sig from the latest GitHub release, verify the SHA-256 checksum and Ed25519 signature against the pinned public key in INSTALL.md before executing anything, and run the non-interactive installer for my chosen scope.
4. Save my slash_range preference and show a live /stats verification preview.
```

See [INSTALL.md](INSTALL.md) for the full agent runbook, local checkout installation, and file footprint reference.

## Usage

### In Antigravity Chat (`/stats`)

Executed locally via a `PreInvocation` Python hook in ~50ms using **0 LLM tokens**:

```text
/stats                        # Default window overview (5h)
/stats 5m | 1h | 24h | today  # Preset or custom <N>m / <N>h / <N>d window overview
/stats 7d | 30d | all         # Multi-day or all-time overview
/stats days                   # 10-day daily token & session ledger
/stats quota | models | sessions
/stats set <range>            # Change default bare /stats view (e.g., /stats set today)
/stats web [stop]             # Start or stop Web Dashboard (auto-closes 3m after tab closes)
/stats onboard                # Interactive setup wizard
```

### Terminal CLI (`agy stats`)

```sh
agy stats                     # Open configured default mode (Web Dashboard or CLI)
agy stats --web [--no-open]   # Start Web Dashboard at http://127.0.0.1:3872
agy stats --cli               # Full terminal telemetry report
agy stats --summary           # Compact 1-line quota & token status
agy stats --quota             # Live server quota pools & reset timers
agy stats --tokens            # Token spend, cache hit rate & daily ledger
agy stats --models            # Per-model token, latency & error breakdown
agy stats --sessions          # Top sessions ranked by token usage
agy stats --tools             # Tool call & shell command counts
agy stats --frustration       # Error-loop & frustration signals
agy stats --today | --days 30 | --weeks 8 | --months 6 | --all
agy stats --json              # Raw structured JSON output
```

### Configuration & Maintenance

```sh
agy stats --onboard           # Re-run interactive setup wizard
agy stats --settings          # Edit preferences (~/.config/agy-stats/config.json)
agy stats --check-update      # Check for a newer signed release
agy stats --update            # Verify Ed25519 + SHA-256 signature and self-update
agy stats --uninstall         # Remove binary and shell wrappers (--purge deletes config)
```

## How It Works

* **Local data sources:** Discovers `~/.gemini/antigravity*` directories (plus `AGY_STATS_DATA_DIRS` and `config.json` `data_dirs`). Token totals are deduplicated from `conversations/*.db` SQLite databases, latency and tool metrics come from session transcripts, and quota status comes directly from live `/usage` data.
* **User-space footprint:** Installs the plugin and skill under `~/.gemini/config/{plugins,skills}/stats/` and preferences at `~/.config/agy-stats/config.json`. Selecting CLI mode adds `~/.local/bin/agy-stats` and a fenced `agy stats` wrapper in your shell config.
* **Security:** Agent installs and `--update` verify offline Ed25519 (`agy-stats.sig`) and SHA-256 (`agy-stats.sha256`) signatures against a pinned public key before running. The web server binds strictly to `127.0.0.1` with loopback `Host`/`Origin` validation, anti-CSRF headers, and a 3-minute idle watchdog.

## Development

```sh
agy plugin validate plugins/stats --strict
./release.sh --local                  # Run pre-flight checks and sign locally
./release.sh <patch|minor|major>      # Dry-run release (--publish to tag and publish)
```

## License

[GPL-3.0](LICENSE)
