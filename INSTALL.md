# Agent Installation Guide (`agy-stats`)

`agy-stats` does not ship standalone shell or PowerShell installer scripts. A coding agent installs it directly using Python 3.8+ standard library modules after verifying the SHA-256 checksum and RFC 8032 Ed25519 release signature.

## Agent Guardrails

* Require **Python 3.8+** (`python3` on Linux, macOS, and WSL2, or `py -3` / `python` on Windows). Stop and tell the user if Python 3.8+ is missing.

* Never use `sudo` or Administrator elevation, never modify system directories, and never install `pip` or `npm` packages.

* Verify both `agy-stats.sha256` and `agy-stats.sig` against pinned public key `45fdf468d952accdcac5b6e3624f550cb065d463c82585bd889408816c686ec1` before executing any downloaded byte of `agy-stats`.

* In non-interactive subshells, always invoke `~/.gemini/config/plugins/stats/bin/agy-stats` (or `~/.local/bin/agy-stats`) directly instead of the interactive `agy stats` shell wrapper function.

## Step 1. Check Python 3.8+

```
python3 -c "import sys; assert sys.version_info >= (3, 8), sys.version; print(sys.version.split()[0])"

```

On Windows PowerShell, substitute `py -3` or `python` for `python3` in all commands below.

## Step 2. Confirm User Preferences

If the user already specified their install scope and default view in chat, use those values directly. Otherwise ask two concise questions in one turn (using `ask_question` or your structured prompt tool when available):

1. **Install scope** (`AGY_INSTALL_SCOPE`):

   * `both` (Recommended): Install both the `/stats` Antigravity plugin and `~/.local/bin/agy-stats` with a fenced `agy stats` shell wrapper.

   * `plugin-only`: Install only the self-contained `/stats` plugin under `~/.gemini/config/plugins/stats/` without touching `~/.local/bin` or shell configuration files.

2. **Default `/stats` view** (`slash_range`):

   * `5h` (Recommended, active 5-hour quota window), `today` (since local midnight), `24h`, `7d`, `days` (10-day daily ledger), or `web` (launch Web Dashboard on `127.0.0.1:3872`).

## Step 3. Verify Signature and Install

Set `AGY_INSTALL_SCOPE` to `both` or `plugin-only` and run this self-contained Python 3.8+ stdlib verification and install script:

```
AGY_INSTALL_SCOPE=both python3 - <<'PY'
import hashlib, os, py_compile, re, subprocess, sys, tempfile, urllib.request

BASE = "https://github.com/segfawlt/agy-stats/releases/latest/download"
URL = f"{BASE}/agy-stats"
PUB_HEX = "45fdf468d952accdcac5b6e3624f550cb065d463c82585bd889408816c686ec1"
SCOPE = os.environ.get("AGY_INSTALL_SCOPE", "both").strip().lower()
if SCOPE not in ("both", "plugin-only"):
    raise SystemExit(f"Invalid AGY_INSTALL_SCOPE: {SCOPE!r}")

def fetch(u):
    req = urllib.request.Request(u, headers={
        "User-Agent": "Mozilla/5.0 (compatible; Google-Agent; +https://developers.google.com/crawling/docs/crawlers-fetchers/google-agent)"
    })
    with urllib.request.urlopen(req, timeout=20) as r:
        return r.read()

P = (1 << 255) - 19
L = (1 << 252) + 27742317777372353535851937790883648493
D = (-121665 * pow(121666, P - 2, P)) % P
I = pow(2, (P - 1) // 4, P)

def xrecover(y):
    xx = (y * y - 1) * pow(D * y * y + 1, P - 2, P) % P
    x = pow(xx, (P + 3) // 8, P)
    if (x * x - xx) % P != 0:
        x = (x * I) % P
    return P - x if (x & 1) else x

BY = (4 * pow(5, P - 2, P)) % P
BX = xrecover(BY)
B = (BX, BY, 1, (BX * BY) % P)

def ed_add(Pt, Qt):
    X1, Y1, Z1, T1 = Pt
    X2, Y2, Z2, T2 = Qt
    A = ((Y1 - X1) * (Y2 - X2)) % P
    Bb = ((Y1 + X1) * (Y2 + X2)) % P
    C = (T1 * 2 * D * T2) % P
    Dd = (Z1 * 2 * Z2) % P
    E, F, G, H = (Bb - A) % P, (Dd - C) % P, (Dd + C) % P, (Bb + A) % P
    return ((E * F) % P, (G * H) % P, (F * G) % P, (E * H) % P)

def ed_mul(Pt, e):
    R, Q = (0, 1, 1, 0), Pt
    while e > 0:
        if e & 1:
            R = ed_add(R, Q)
        Q = ed_add(Q, Q)
        e >>= 1
    return R

def ed_enc(Pt):
    X, Y, Z, _ = Pt
    zi = pow(Z, P - 2, P)
    x, y = (X * zi) % P, (Y * zi) % P
    return (y | ((x & 1) << 255)).to_bytes(32, "little")

def ed_dec(bs):
    if len(bs) != 32:
        return None
    y = int.from_bytes(bs, "little") & ((1 << 255) - 1)
    if y >= P:
        return None
    xs = (bs[31] >> 7) & 1
    u, v = (y * y - 1) % P, (D * y * y + 1) % P
    x = (u * pow(v, 3, P) * pow(u * pow(v, 7, P), (P - 5) // 8, P)) % P
    if (v * x * x) % P != u:
        if (v * x * x) % P == (-u) % P:
            x = (x * I) % P
        else:
            return None
    if x == 0 and xs == 1:
        return None
    if (x & 1) != xs:
        x = P - x
    return (x, y, 1, (x * y) % P)

def verify_ed25519(pub32, msg, sig64):
    if len(pub32) != 32 or len(sig64) != 64:
        return False
    S = int.from_bytes(sig64[32:], "little")
    if S >= L:
        return False
    A, R = ed_dec(pub32), ed_dec(sig64[:32])
    if A is None or R is None:
        return False
    k = int.from_bytes(hashlib.sha512(sig64[:32] + pub32 + msg).digest(), "little") % L
    return ed_enc(ed_mul(B, S)) == ed_enc(ed_add(R, ed_mul(A, k)))

raw = fetch(URL)
exp_sha = (fetch(URL + ".sha256").decode("utf-8", "replace").strip().split() or [""])[0].lower()
if not re.fullmatch(r"[0-9a-f]{64}", exp_sha) or hashlib.sha256(raw).hexdigest().lower() != exp_sha:
    raise SystemExit("SHA-256 verification failed.")

sraw = fetch(URL + ".sig")
tok = (sraw.decode("utf-8", "ignore").strip().split() or [""])[0]
sig_b = bytes.fromhex(tok) if re.fullmatch(r"[0-9a-fA-F]{128}", tok) else (sraw if len(sraw) == 64 else None)
if sig_b is None or not verify_ed25519(bytes.fromhex(PUB_HEX), raw, sig_b):
    raise SystemExit("Ed25519 signature verification failed.")

if not raw.startswith(b"#!/usr/bin/env python3"):
    raise SystemExit("Invalid agy-stats payload header.")

with tempfile.TemporaryDirectory(prefix="agy-stats-") as tmp:
    bin_path = os.path.join(tmp, "agy-stats")
    with open(bin_path, "wb") as f:
        f.write(raw)
    py_compile.compile(bin_path, cfile=bin_path + ".pyc", doraise=True)
    os.chmod(bin_path, 0o755)
    subprocess.run(
        [sys.executable, bin_path, "--install", f"--{SCOPE}", "--yes", "--update-url", URL],
        env={**os.environ, "AGY_NONINTERACTIVE": "1"},
        check=True,
    )
PY

```

### Installing from a Local Git Checkout

If the user already cloned this repository locally, run the built-in installer directly after verifying `sha256sum -c agy-stats.sha256`:

```
python3 ./agy-stats --install --both --yes        # Or --plugin-only --yes

```

## Step 4. Apply Preferences and Verify

Persist the user's chosen `slash_range` and print a live verification preview (if the user selected `web`, preview `5h` in the terminal so verification does not block on a long-running HTTP server):

```
~/.gemini/config/plugins/stats/bin/agy-stats --settings slash_range=5h
~/.gemini/config/plugins/stats/bin/agy-stats --version
~/.gemini/config/plugins/stats/bin/agy-stats --slash 5h

```

On Windows, the bundled plugin script is at `$HOME\.gemini\config\plugins\stats\bin\agy-stats` (invoke via `py -3` or `python`).

## Reference for Agents

### User-Space Footprint

| Component | Path | Installed When | 
| ----- | ----- | ----- | 
| Antigravity `/stats` plugin & runtime | `~/.gemini/config/plugins/stats/` (`bin/agy-stats`, `plugin.json`, `hooks.json`) | `both` and `plugin-only` | 
| Antigravity `/stats` chat skill | `~/.gemini/config/skills/stats/SKILL.md` | `both` and `plugin-only` | 
| User configuration | `~/.config/agy-stats/config.json` | `both` and `plugin-only` | 
| Terminal CLI executable | `~/.local/bin/agy-stats` (`agy-stats.cmd` on Windows) | `both` only | 
| Scoped `agy stats` shell hook | `~/.config/fish/functions/agy.fish`, or fenced `# >>> agy-stats >>>` block in `~/.bashrc`, `~/.zshrc`, or PowerShell `$PROFILE` | `both` only | 

### Non-Interactive Settings Keys

Configure preferences without TTY prompts via `~/.gemini/config/plugins/stats/bin/agy-stats --settings <key>=<value> ...`:

* `slash_range=<range>`: Default `/stats` output (`5h`, `today`, `24h`, `7d`, `days`, `all`, `web`, or any `<N>m` / `<N>h` / `<N>d`).

* `slash_sections=<csv>`: Comma-separated `/stats` sections (`quota,kpis,chart,models,sessions`).

* `default_mode=<web|cli>`: Default mode when running bare `agy stats` in a terminal.

* `auto_check_updates=<true|false>` and `auto_update=<true|false>`: Signed update check behavior.

* `web.port=<int>` and `web.open_browser=<true|false>`: Local web server port (default `3872`) and browser auto-open toggle.

### Upgrades and Clean Removal

```
~/.gemini/config/plugins/stats/bin/agy-stats --check-update
~/.gemini/config/plugins/stats/bin/agy-stats --update
~/.gemini/config/plugins/stats/bin/agy-stats --uninstall --dry-run
~/.gemini/config/plugins/stats/bin/agy-stats --uninstall          # Add --purge to also delete ~/.config/agy-stats

```