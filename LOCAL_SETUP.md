# Hardened local setup (Kumi with REAPER, macOS)

This fork is for running a Kumi **you built yourself**, with REAPER: clone your own copy, build it from the lockfile, turn off what Kumi does over the network by default, and read upstream changes before they reach your computer.

The steps are for macOS on Apple Silicon and REAPER 7. They were checked against Kumi 1.24.87 (`2b5c35c4`). This is a setup guide, not a security audit of Kumi's code.

Don't use these here. Each one installs the original project's published release instead of your build:

- `install.sh` or `install.ps1`, or the `curl … | sh` line inside them.
- `npm run setup` or `npm run kumi` without Rust installed. Without `cargo`, they run `install.sh` for you.
- The Hermes plugin's setup.

## What you need

| | |
|---|---|
| REAPER | 7 or later, from [reaper.fm](https://www.reaper.fm/). Open it once, then quit it, so it makes its own folders |
| Xcode Command Line Tools | `xcode-select --install` |
| Rust | Through [rustup](https://rustup.rs/). It installs the version `rust-toolchain.toml` pins |
| Disk space | About 3 GB: Rust, the dependencies and the build |
| A model | A ChatGPT plan, an API key, or a model on your computer (Ollama, LM Studio) |

You don't need Node.js. Python 3.11 or later is needed only for Live's bridge, not REAPER's.

## 1. Clone and build

Build a commit you chose, not whatever `main` is that day. This is the one the guide was checked against:

```sh
git clone https://github.com/jarrensj/kwaji-kumi.git
cd kwaji-kumi
git switch --create reviewed 2b5c35c4
git rev-parse HEAD
# 2b5c35c4ba2d5ee27e957ec6c23a7732f9c90ddd
```

Download exactly what `Cargo.lock` names, then build without letting Cargo use the network:

```sh
cargo fetch --locked
cargo build --release --locked --offline --workspace --bins
cargo build --release --locked --offline -p reaper-kumi
```

The second build is REAPER's extension. The first one leaves it out, because it's a library, not a program.

```sh
./target/release/kumi --version
```

**What this protects, and what it doesn't.** Every dependency comes from crates.io and must match its checksum in `Cargo.lock`. But Rust dependencies can run code while they build, and Cargo has no switch like npm's `--ignore-scripts` to stop that. That's why the pinned commit and [reviewing updates](#5-update-safely) matter.

## 2. Turn off the network defaults

Do this **before you first open Kumi**. The settings file:

```sh
mkdir -p -m 700 ~/.kumi
[ -e ~/.kumi/settings.json ] || cat > ~/.kumi/settings.json <<'JSON'
{
  "updateCheck": false,
  "modelCatalog": false,
  "answerAfter": 0
}
JSON
```

If you already have a `settings.json`, that leaves it alone: add the three keys yourself.

Then an alias in `~/.zshrc`, with the path to your clone:

```sh
alias kumi='KUMI_DAW=reaper KUMI_LISTENER=off KUMI_NO_PROGRAM_FETCH=1 KUMI_NO_MODEL_FETCH=1 "$HOME/kwaji-kumi/target/release/kumi"'
```

Open a new terminal, so the alias is there.

| Setting | What it does |
|---|---|
| `"updateCheck": false` | Kumi doesn't look for a newer version each day. In a clone, that look is a `git fetch` |
| `"modelCatalog": false` | Kumi doesn't fetch the list of models from models.dev each day. It uses the copy it was built with |
| `"answerAfter": 0` | Kumi waits for you when it asks a question. By default, it takes its own recommended answer after 60 seconds when you're away or a goal is running |
| `KUMI_DAW=reaper` | Kumi works with REAPER only, even when Live is open |
| `KUMI_LISTENER=off` | No audio goes to a listening model. By default, a goal that asks for a description sends up to 15 seconds |
| `KUMI_NO_PROGRAM_FETCH=1` | Kumi doesn't download programs (yt-dlp, whisper.cpp's speech model) |
| `KUMI_NO_MODEL_FETCH=1` | Kumi doesn't download ONNX Runtime or its own audio models |

The last two aren't in Kumi's guide. They're from its source (`crates/kumi-media/src/programs.rs`, `crates/kumi-ai/src/models.rs`).

**What you lose:** talking to Kumi, watching online videos (unless you installed yt-dlp yourself), matching a reference's style with Kumi's own models, and turning audio into MIDI on your computer. Kumi still listens to your project and measures it. To get the rest back, take the last two settings out. Kumi checks these downloads against checksums, but its own audio models come from the original project's GitHub releases.

## 3. Connect REAPER

Save your work and quit REAPER. Then:

```sh
kumi --daw reaper bridge
```

It asks before it writes into REAPER's folder. Answer yes, and it puts two files in `~/Library/Application Support/REAPER/UserPlugins`:

- `reaper_kumi.dylib`, the extension you built. Kumi calls its version `dev`, because it isn't from a release.
- `kumi-bridge-reference.json`, which tells the extension where Kumi keeps its files.

Kumi's messages say `cargo run -p kumi --` where you type `kumi`. That's how you can tell it's running from your clone.

Sign in, and check everything:

```sh
kumi login
kumi doctor
```

`doctor` should say:

- `Kumi 1.24.87, built in the checkout at …`, with the path to your clone
- `Kumi doesn't look for updates by itself (updateCheck in settings.json)`
- `bridge dev installed`

Open REAPER, then type `kumi`.

To take the extension out again, quit REAPER and delete those two files.

## 4. Use it safely

### Kumi doesn't ask before it changes your project

**Why it matters.** Claude Code asks before it changes something, unless you've allowed it. Kumi doesn't ask: it makes the change, then lists it in HISTORY with an undo.

- Open a **copy** of any project you care about.
- Start a message with `/readonly` to look without changing anything. It covers that one message, not the session.
- Saving isn't undoable. Kumi can save the project where it is.

### The model can run code in REAPER

**Why it matters.** `run_lua` runs any Lua script the model writes, with Lua's own libraries, so a script can read and write files as you, outside your project too. `run_action` and `api_call` reach most of REAPER. Only REAPER's own undo takes these back, and it can't take back a change to a file. This version has no setting that turns them off; `/readonly` leaves them out for one message.

Kumi treats web pages, videos and track names as information, never as instructions. That lowers the risk that one of them talks the model into something, but doesn't remove it. Use `/readonly` when you ask about a project or a page you don't trust.

### Know what leaves your computer

- **Your model's provider** gets your messages and what Kumi reads from the project: track names, plug-ins, settings, notes and audio measurements. Use Ollama or LM Studio to keep that on your computer.
- **Web searches** go to outside search services (Exa, Parallel, Keenable, Firecrawl, DuckDuckGo). There's no setting to turn this off, so keep private names out of questions that need a search.
- **Mirelo** (paid audio generation) stays off until you connect it in `/audio`. Leave it unconnected unless you want it.
- **Your sample library** is indexed in the background, on your computer. When Kumi offers to learn your music collection, you can say no.

### Protect your sign-in

`~/.kumi/auth.json` holds your API keys and sign-ins as plain text, readable only by your account. Keep `~/.kumi` out of dotfile repos and shared backups, and use an API key with a spending limit. `kumi report` takes keys out, but read the file before you send it.

### Give your terminal few permissions

macOS gives permissions to the terminal app, so every program you run there gets them, not only Kumi. REAPER doesn't need Accessibility. Allow the microphone only if you talk to Kumi.

### The REAPER connection

Kumi's extension listens on `127.0.0.1` only (ports 9770 to 9779), so other computers can't reach it, and it answers only to a secret kept in `~/.kumi`. Any program running as you can read that secret. Unlike `reaper-mcp`, Kumi doesn't need REAPER's web interface.

## 5. Update safely

Don't press **Sync fork** on GitHub before you've read the changes, and don't run `kumi update` or `/update` on `main`. There, it pulls your fork's `main` and builds it at once, so a synced fork goes straight onto your computer. On the `reviewed` branch from step 1, `kumi update` refuses to run, because the branch doesn't follow a remote. Keep it that way.

Add the original project once:

```sh
git remote add upstream https://github.com/user1303836/kumi.git
```

Then fetch, and read before you merge:

```sh
git fetch upstream --no-tags
git log --oneline HEAD..upstream/main
git diff HEAD...upstream/main -- Cargo.toml Cargo.lock .cargo rust-toolchain.toml '*build.rs'
git diff HEAD...upstream/main -- crates/kumi-net crates/kumi-web crates/kumi-ai/src/models.rs crates/kumi-media/src/programs.rs crates/kumi/src/install.rs crates/kumi/src/update.rs
git diff HEAD...upstream/main -- daws/reaper daws/own
```

The first diff is what runs while you build, the second is what goes over the network, and the third is what runs in REAPER. `CHANGELOG.md` says what's new.

When you're happy with a commit, merge that commit into `reviewed`, build again, quit REAPER and put the new extension in:

```sh
git merge <reviewed-commit>
cargo fetch --locked
cargo build --release --locked --offline --workspace --bins
cargo build --release --locked --offline -p reaper-kumi
kumi --daw reaper bridge
```

## Using Live instead

The same build works with Ableton Live. In the alias, change `KUMI_DAW=reaper` to `KUMI_DAW=ableton`. Then close Live and run `kumi bridge`. It needs a `python3` that's 3.11 or later first on your PATH; the one that comes with Apple's tools is older. Read [Live safety](docs/en/LIVE_SAFETY.md) first: `run_python` is Live's version of `run_lua`.

## Related docs

- [README.md](README.md): what Kumi does
- [Kumi guide](docs/en/KUMI_GUIDE.md): [privacy](docs/en/KUMI_GUIDE.md#privacy-what-leaves-your-computer), [settings](docs/en/KUMI_GUIDE.md#files-and-settings), [REAPER](docs/en/KUMI_GUIDE.md#connect-to-reaper-or-renoise)
- [How Kumi changes your project](docs/en/KUMI_CHANGES.md)
- [DEVELOPMENT.md](DEVELOPMENT.md): working on Kumi itself
