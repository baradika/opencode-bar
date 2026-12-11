# opencode-bar

An unofficial [opencode](https://github.com/anomalyco/opencode) build that keeps a free-tier turn
moving. It prepares a free account for you on the first run and then keeps working from a pool of
them, so you do not bring your own account and you do not set anything up by hand.

All credit for the editor, the TUI and the whole foundation goes to the opencode project
(<https://github.com/anomalyco/opencode>). This is a build on top of it, not a fork of its authors.
See [NOTICE](NOTICE).

## What it does

- You run `opencode-bar` and get the usual opencode TUI, with your own settings and folders.
- The first run spends a short moment preparing a free account for you ("setting up your account"),
  then opens the TUI and keeps preparing more in the background while you work.
- Requests go out on a free key taken in turn from that pool. If a key is out of quota for the
  moment, the turn moves on to the next key after about a second, so it usually keeps going. A key
  whose account has already used its weekly free allowance is skipped the same way, and the turn
  looks further down the pool before giving up. If the whole pool is out, the turn stops and says so.
- If the moment is bad for the whole network, or too many free accounts from one address trip the
  provider's shared-address limit, it reconnects by itself and carries on with the same request. It
  writes what it did to a log instead of into your chat.
- Its free models appear in the model picker with a `TH-` prefix, and one of them is selected for you
  as soon as the first account is ready.
- On top of the usual TUI there are a few extras: `/combo` builds a set of models that rotate turn
  by turn, and `/settings` adds the Caveman and Ponytail reply styles and the RTK token saver. All
  of them are off until you turn them on.
- Nothing is asked of you: no sign-up page, no key to paste. The one thing it needs from the machine
  is Node.js 20 or newer, used by the account helper on the first run. If it is missing, the setup
  screen says so instead of opening a chat that cannot answer.

## Requirements

The binary is self-contained. The account helper that it installs on the first run is not, so
the machine needs:

- Node.js 20 or newer, with npm. The helper is a Node program.
- Internet access: to fetch the helper from GitHub, to the npm registry and the Playwright browser
  download (about 40 MB plus a browser), and to the model providers.
- A Chromium based browser and the libraries it links against. The helper drives Chromium headless
  to create the accounts. A normal desktop usually has one already. A fresh or minimal Linux,
  including a new WSL distro, usually does not, and the setup then stops at "setting up your
  account" until it is there.
- bash on Linux. On Windows the helper is started through bash as well, so use WSL or Git Bash.

curl or wget is only needed for the automatic installer. There is no Python involved.

## Install

### Automatic (recommended)

Linux:

```bash
curl -fsSL https://github.com/baradika/opencode-bar/releases/latest/download/install.sh | sh
```

If `curl` is not installed, use `wget`:

```bash
wget -qO- https://github.com/baradika/opencode-bar/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
$p = "$env:TEMP\opencode-bar-install.cmd"
Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/baradika/opencode-bar/releases/latest/download/install.cmd" -OutFile $p
Unblock-File $p
& $p
```

The installer picks the file for your machine, checks it, installs it to `~/.local/bin` (Windows:
`%USERPROFILE%\bin`), puts that folder on your `PATH`, and prints the version. Run the same command
again later to upgrade.

Want to look first? Add `--check` to see what it would do, or `--dry-run` to see the plan. To pin a
release: `... | sh -s -- --tag v2.5.0`.

### By hand

1. **Download** the file for your machine from the
   [latest release](https://github.com/baradika/opencode-bar/releases/latest), plus `SHA256SUMS`:

   | File | Machine |
   |---|---|
   | `opencode-bar-linux-x64` | Linux, x86_64 |
   | `opencode-bar-linux-arm64` | Linux, ARM64 |
   | `opencode-bar-windows-x64.exe` | Windows, x86_64 |
   | `opencode-bar-windows-arm64.exe` | Windows, ARM64 |

   macOS builds are not published yet.

2. **Verify it** (optional, but it tells you the download finished):

   ```bash
   cd ~/Downloads
   shasum -a 256 -c SHA256SUMS --ignore-missing     # Linux: sha256sum -c SHA256SUMS
   ```

3. **Install it**:

   ```bash
   mkdir -p ~/.local/bin
   mv ~/Downloads/opencode-bar-linux-x64 ~/.local/bin/opencode-bar
   chmod +x ~/.local/bin/opencode-bar
   ```

   Windows:

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\bin" | Out-Null
   Move-Item "$env:USERPROFILE\Downloads\opencode-bar-windows-x64.exe" `
             "$env:USERPROFILE\bin\opencode-bar.exe"
   Unblock-File "$env:USERPROFILE\bin\opencode-bar.exe"
   ```

4. **Make it callable** (once):

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc   # zsh
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc  # Linux
   source ~/.zshrc      # or ~/.bashrc
   ```

   Windows: `setx PATH "$env:USERPROFILE\bin;$env:Path"`, then open a new terminal.

5. **Run it**:

   ```bash
   opencode-bar
   ```

## Using it

```bash
opencode-bar                                         # the TUI
opencode-bar run "explain what this repository does" # one-shot, no TUI
opencode-bar service restart                         # after replacing the binary with a newer build
```

After the first run, the account helper is already installed, so later starts skip the setup screen
and open the TUI straight away.

## Where things live

```
~/.config/opencode/bara-pool.txt         the free accounts it rotates over
~/.config/opencode/harvest/              accounts the helper made, and its run logs under runs/
~/.config/opencode/bara-setup.log        what setup is doing, and what it is missing
~/.config/opencode/bara-proxies.txt      optional proxy list it rotates over
~/.opencode-registrar/                   the account helper itself (installed on first use)
~/.local/share/opencode/bara-hop-warp/   what it did when it reconnected, in warp.log
```

After upgrading the binary, run `opencode-bar service restart` once: a running process keeps the
code it already loaded.

To remove everything: delete `~/.local/bin/opencode-bar`, then those files and folders.

## Troubleshooting

- **The setup screen says Node.js is missing.** The account helper needs Node.js 20 or newer. Install
  it from <https://nodejs.org>, then run `opencode-bar` again.
- **It hangs on "setting up your account" on a fresh or minimal Linux, including a new WSL
  install.** The helper needs Chromium and the libraries it links against. Install them once:

  ```bash
  cd ~/.opencode-registrar
  sudo npx playwright install-deps chromium
  npx playwright install chromium
  ```

  Then run `opencode-bar` again. Installing Google Chrome from its `.deb` also works. The details
  are in [Requirements](#requirements).
- **It sits on "setting up your account" and you want to see what it is doing.** Open
  `~/.config/opencode/bara-setup.log`. It lists the exact Node.js and browser it found, with
  versions, or that one is missing and where it looked, or that a browser was found but does not
  run (with the loader error, which is usually a missing system library such as `libnss3.so`). It
  also shows the registrar status, how many accounts are ready, the helper's own output, and the
  path to the helper's full log for the current run. The setup screen shows the same path.
- **A turn stops and says the key is rate limited.** Every key in the pool was out of quota at that
  moment, so it stopped after a short wait instead of sitting on the limit. Try again once it clears.
- **It says many free accounts are sharing this network address.** The provider caps how many free
  accounts one address may use, so a large pool trips it quickly. The turn reconnects to a fresh
  address by itself. If it keeps happening, the pool is large relative to the addresses available,
  so give it more addresses with `OPENCODE_WARP_PROXIES` or `OPENCODE_WARP_SOCKS`, or use fewer
  accounts at once.
- **It reconnected on its own during a turn.** That is the rotation taking a fresh address when the
  network was bad for the whole pool, including when the provider answers that too many free
  accounts are sharing one address. It does not change your chat, and it writes what it did to
  `~/.local/share/opencode/bara-hop-warp/warp.log`.
- **It still cannot answer after a while.** Check the pool file
  `~/.config/opencode/bara-pool.txt` is not empty, then restart with
  `opencode-bar service restart`.
- **Alpine or another musl Linux.** The release ships glibc builds only. There is no musl asset.
- **You upgraded the binary and nothing changed.** Run `opencode-bar service restart` once, because a
  running process keeps the code it already loaded.

When you open an issue, use the [bug report template](.github/ISSUE_TEMPLATE/bug-report.yml) and
include the exact version and error text.

## License

MIT, inherited from the [upstream project](https://github.com/anomalyco/opencode). `LICENSE` must
travel with any binary taken from here; `NOTICE` lists third-party components and the
non-affiliation statement.
