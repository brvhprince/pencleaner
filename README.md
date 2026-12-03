# PenCleaner

A macOS cleaner in the spirit of CleanMyMac: find what's eating your disk, clear junk,
and keep the machine quick. Rust engine, Tauri 2 shell, Svelte 5 UI.

## Layout

```
crates/core   scanning and cleanup engine (no Tauri dependency, unit-tested)
src-tauri     IPC commands, progress channels, app state
ui            Svelte 5 frontend (Vite root)
```

## Install

PenCleaner isn't distributed as a download yet: you build it from source and sign it with
your own Apple certificate. It runs on macOS 12 or later.

### 1. Install the tools

| Tool | Install | Check |
|---|---|---|
| Xcode command line tools | `xcode-select --install` | `xcode-select -p` |
| Rust, via rustup | see below | `cargo --version` |
| Node 22 | [nodejs.org](https://nodejs.org) or `brew install node@22` | `node --version` |
| pnpm 10 | `npm install -g pnpm@10` | `pnpm --version` |

Install Rust with [rustup](https://rustup.rs), not Homebrew's `rust` (if you have that,
run `brew uninstall rust` first):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"   # or open a new terminal
```

You don't pick a Rust version. `rust-toolchain.toml` pins one, and rustup installs it, with
its components, the first time you run `cargo` in the project. Homebrew's `rust` ignores
that file, which is why it won't do.

### 2. Get the code and its dependencies

```bash
git clone https://github.com/brvhprince/pencleaner.git
cd pencleaner
pnpm install
```

### 3. Run it in development

```bash
pnpm tauri dev
```

The first run downloads the pinned Rust and compiles everything, so it can take several
minutes. Later runs only rebuild what changed. The window opens when the build finishes.

In development the app runs inside your terminal, so macOS applies the terminal's
permissions. Give Full Disk Access to the terminal (or IDE) you launch it from (step 6).

### 4. Set up signing (once per Mac)

The installed app has to be signed with a certificate that stays the same from build to
build. macOS ties Full Disk Access to the signature: with a throwaway (ad-hoc) signature,
each rebuild would lose the permission. A free Apple Development certificate is enough
for your own Mac:

1. Open Xcode → **Settings → Accounts**, add your Apple ID if it isn't there, select it,
   and click **Manage Certificates…**.
2. Click **+** → **Apple Development**.
3. List your signing certificates:
   ```bash
   security find-identity -v -p codesigning
   ```
   ```
   1) A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6E7F8A9B0 "Apple Development: you@example.com (XXXXXXXXXX)"
   ```
4. Save the 40-character SHA-1 of yours to `.signing-identity` in the project folder:
   ```bash
   echo A1B2C3D4E5F6A7B8C9D0E1F2A3B4C5D6E7F8A9B0 > .signing-identity   # your SHA-1
   ```

Use the SHA-1, not the name: an expired certificate can have the same name as the current
one. `.signing-identity` is gitignored because it belongs to your Mac. You can set
`PENCLEANER_SIGNING_IDENTITY` instead.

Apple Development certificates last a year. When yours expires, the release script says
so; create a new one the same way and replace the SHA-1. Full Disk Access survives the
renewal.

### 5. Build and install the app

Quit PenCleaner if it's running from `/Applications`, then:

```bash
scripts/release.sh               # build, sign, verify, self-test, install to /Applications
scripts/release.sh --dmg         # also make a .dmg
scripts/release.sh --no-install  # build and verify only; leave /Applications alone
```

A full release build takes around 15 minutes. The script:

1. Builds the release app with `pnpm tauri build`.
2. Signs it with your certificate and the hardened runtime.
3. Checks the signature and the entitlements.
4. Runs `PenCleaner --self-test` to confirm the malware engine starts in the signed app.
5. Moves any existing `/Applications/PenCleaner.app` to the Trash, so you can get it back,
   and installs the new build.

The app is left at `target/release/bundle/macos/PenCleaner.app`, and the disk image at
`target/release/bundle/dmg/`.

### 6. Grant Full Disk Access

Without it, macOS hides Mail, Safari, app containers and more from every scan.

1. Open **System Settings → Privacy & Security → Full Disk Access**.
2. Turn on **PenCleaner**. If it isn't listed, click **+** and pick
   `/Applications/PenCleaner.app`.
3. Quit and reopen PenCleaner.

You only do this once per Mac. Later builds signed with the same certificate keep the
permission.

### Updating

```bash
git pull
pnpm install
scripts/release.sh
```

### Uninstalling

Quit PenCleaner (including its menu bar icon) and turn off **Open at Login** in its
Settings. Then delete the app and its data:

```bash
rm -rf /Applications/PenCleaner.app "$HOME/Library/Application Support/com.pen.cleaner"
```

### Sharing the app with other Macs

A build signed with an Apple Development certificate only opens on your own Mac:
Gatekeeper blocks it elsewhere. Other people should build it themselves with the steps
above. Distributing a ready-made build needs a paid Developer ID certificate and Apple
notarization, which `scripts/release.sh` doesn't do yet.

### Windows

CI builds an unsigned Windows installer on every push to `main`. Download it from the
run's **Artifacts** (`PenCleaner-windows-installer`) on the Actions tab. Windows
SmartScreen warns the first time: click **More info → Run anyway**.

To build it on a Windows PC, install the [Tauri prerequisites](https://tauri.app/start/prerequisites/)
(Visual Studio C++ Build Tools and WebView2), plus rustup, Node 22 and pnpm 10, then:

```powershell
pnpm install
pnpm tauri build --bundles nsis   # installer in target\release\bundle\nsis\
```

### Troubleshooting

| Problem | Cause and fix |
|---|---|
| `failed to run 'cargo metadata' ... No such file or directory (os error 2)` | `cargo` isn't installed or isn't on your `PATH`. Install Rust (step 1), then `source "$HOME/.cargo/env"` or open a new terminal. |
| `xcrun: error: invalid active developer path` or `linker 'cc' not found` | The Xcode command line tools are missing: `xcode-select --install`. |
| `pnpm: command not found` | `npm install -g pnpm@10`. |
| `No signing identity` | Do step 4. |
| `Signing identity … isn't a valid code-signing identity` | The certificate expired or isn't in this Mac's keychain. Create a new one (step 4) and update `.signing-identity`. |
| `PenCleaner is running from /Applications` | Quit it, including the menu bar icon, and run the script again. |
| `Missing entitlement` or a crash with "Code Signature Invalid" | `src-tauri/Entitlements.plist` must keep `com.apple.security.cs.allow-unsigned-executable-memory`. Protection's engine (yara-x → wasmtime) generates code at runtime, and the hardened runtime kills the app without it. |
| Scans miss Mail, Safari or app data | Full Disk Access isn't granted (step 6). In development, grant it to your terminal or IDE. |
| "PenCleaner can't be opened" on another Mac | The build is signed for your Mac only. See *Sharing the app with other Macs*. |

## Develop

Day-to-day commands, once the app installs:

```bash
pnpm tauri dev                 # the app
pnpm dev                       # UI only, in a browser, backed by ui/src/lib/mock.ts
cargo test -p pencleaner-core  # engine tests
cargo run --release -p pencleaner-core --example scan -- ~/Sites   # Space Lens from the terminal
cargo run --release -p pencleaner-core --example cleanup [developer] # Cleanup dry run (never deletes)
cargo run --release -p pencleaner-core --example clutter [folder]    # My Clutter dry run (never deletes)
cargo run --release -p pencleaner-core --example apps                # Applications dry run (never deletes)
cargo run --release -p pencleaner-core --example perf                # Performance readout (runs no tasks)
cargo run --release -p pencleaner-core --example updates             # App Updater check (installs nothing)
cargo run --profile scan -p pencleaner-core --example protect        # malware + background-item scan (removes nothing)
cargo run --profile scan -p pencleaner-core --example protect -- --privacy   # privacy traces + app permissions
cargo run --release -p pencleaner-core --example verify_update -- /Applications/Maccy.app
                                                                     # full download + verification, no install
```

In a browser, `http://localhost:1420/#module=spacelens&autoscan&open=/Users/wanpeninsula&select&review`
drives Space Lens through every state against the mock backend, and
`#module=cleanup&autoscan&review=projects` (or `&confirm`, `&clean`) does the same for Cleanup,
`#module=clutter&autoscan&review=similar` for My Clutter, and
`#module=applications&autoscan&review=apps&expand` (or `&confirm`) for Applications, and
`#module=performance&autoscan&review=background` (or `tasks&run`, `memory`, `snapshots`) for Performance,
`#module=smartcare&autoscan&run` for Smart Care, and `#module=activity` (or `&noactivity`) for My Activity.

## Modules

| Module | What it does |
|---|---|
| Smart Care | One scan across Cleanup, Performance and app leftovers; runs only safe, recommended items |
| Cleanup | System, developer, AI, Mail and Trash junk |
| Performance | Maintenance tasks, memory, login and background items, Time Machine snapshots |
| Protection | Malware scan with Apple's XProtect rules, suspicious background items, privacy traces, app permissions, background watcher |
| Applications | Uninstaller with support files, App Updater, leftovers of removed apps, installer files |
| My Clutter | Duplicates, similar images, large and old files, Downloads |
| Space Lens | Bubble map of what's using the disk |
| Settings | Thresholds, network switches, watcher, and the Ignore List (⌘,) |
| Menu bar | Mac health, protection status, disk/memory/CPU (temperature and fan on Intel)/battery/network/Trash tiles, one recommendation |
| Scheduled Smart Care | Remind, or clean self-rebuilding junk (caches, logs, temp files) on a schedule; never prompts |
| Open at Login | Registered with SMAppService; starts in the menu bar only |
| My Activity | History of everything freed, removed or run (`~/Library/Application Support/com.pen.cleaner/activity.jsonl`) |

## Settings and the Ignore List

Stored in `~/Library/Application Support/com.pen.cleaner/settings.json`. Ignore rules are either
a **folder** (never scanned or reported by any module) or a single **item** keyed
`<module>:<id>` (e.g. `updates:/Applications/X.app@2.0` skips one version only). Rules are
applied in Rust right after each scan and to cached results the moment you add one, so a
clean can never reach an ignored item. Malware detections can't be ignored.

## Safety

Every removal passes `crates/core/src/safety.rs`, which refuses system paths, home and
standard folders, and `~/Library/*` roots, including when reached through a symlink.
User files go to the Trash; only regenerable data (caches, build output) is deleted outright.
Anything that needs root (root-owned apps, system launch daemons) goes through one
standard macOS password prompt, and only for paths on a short allowlist
(`/Applications/*.app`, `/Library/{LaunchAgents,LaunchDaemons,PrivilegedHelperTools,…}/<item>`).
Cleanup only acts on item ids from its own last scan report, so the UI can never ask it to
delete an arbitrary path, and anything carrying a warning needs a second confirmation.
Scans never download iCloud placeholders and never touch access times.

## Before committing

Run `scripts/check.sh`. It runs what CI runs, with the same Rust (pinned in
`rust-toolchain.toml`): the UI type-check and build, macOS lint and tests, and Windows
lint plus a build of the Windows test program (via `cargo-xwin`). With Wine installed it
runs the Windows tests too; otherwise those only run on CI. For the Windows steps, install
`cargo install cargo-xwin`, and optionally `brew install --cask wine-stable`.

## License

MIT. See [LICENSE](LICENSE). 
