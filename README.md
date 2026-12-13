# narwhallice for Windows

**Create instrumental music locally on Windows from a text description — with no Python, no cloud account, live GPU & memory telemetry, atomic album tagging, and a built-in MCP Operator Seat for AI agents.**

**narwhallice** is a local, offline-first desktop music studio for Windows 10/11 (64-bit) PCs. It bundles a native GPU-accelerated (**Vulkan**, with automatic CPU fallback) inference engine and its required C++/OpenMP runtime libraries directly inside the application so you can download a single quantized [ACE Music v1 Flash](https://acemusic.ai) model file once, generate instrumental tracks on-device with live progress and hardware bottleneck diagnostics, organize outputs into collapsible albums with atomic tags, export lossless WAV or FLAC audio, and optionally hand the controls to any MCP-compatible AI agent.

> **Self-Contained Windows Preview Release (NSIS & MSI).** Download the latest installer directly from [GitHub Releases](https://github.com/MushroomFleet/narwhallice-windows/releases) — bundles the Vulkan + AVX2 inference engine, Microsoft C++/OpenMP runtime libraries, and WebView2 bootstrapper with no Python or separate runtime setup required. Because preview builds are currently unsigned, click **More info → Run anyway** if Windows SmartScreen prompts on first launch.

---

## Highlights

- **100% local & private:** All music generation, playback, library management, hardware monitoring, and audio export run on your PC. The only network activity is checking and downloading the model file on first run.
- **No Python or runtime setup:** The native Vulkan/CPU inference engine and Microsoft VC++/OpenMP runtime DLLs ship inside the installer — no virtual environments, conda, CUDA toolkit, or separate redistributables required.
- **Universal Vulkan GPU + automatic CPU fallback:** Automatically detects and prioritizes your discrete or integrated GPU (Intel Arc, AMD Radeon, or NVIDIA GeForce) via Vulkan, falls back cleanly to CPU if no Vulkan GPU is present, and lets you switch or re-scan compute devices anytime in **⚙ Settings**.
- **Live `0% → 100%` generation progress & Hardware PerfMon:** Watch real-time synthesis phases (`Planning` → `Composing` → `Diffusion` → `Decoding` → `Saving`), chunk-by-chunk rendered seconds, synthesis windows, and rolling ETA alongside a clickable top-bar GPU/RAM telemetry badge, per-app GPU contention alerts (identifying competing apps including WebView2 hosts), and `±N%` pace deltas compared to your fastest prior runs.
- **Music Library tab, Album Gallery, Playlists & Persistent Player Bar:** Browse albums as color-coded cover cards, play tracks continuously across all tabs via a shared bottom **Player Bar** (Previous, Play/Pause, Next, Repeat `Off` / `All` / `Single`, Seek, Volume/Mute, `+ Playlist`), build custom ordered **Playlists** across multiple albums, and export an entire album or playlist as numbered lossless **WAV** or **FLAC** files straight into your Windows **Music** folder (`Music\<Album Name>\`) in one click.
- **Atomic tags & collapsible albums:** Organize tracks with Gmail-style atomic tags into collapsible albums (multi-tagged songs appear in every matching album), filter with `All (AND)` / `Any (OR)` / `Untagged`, and manage tags from the dedicated **Tag Manager** tab without ever corrupting sibling tags.
- **Built-in MCP Operator Seat & ACE-Flash structure tooling:** Let MCP-compatible agents (Antigravity, Claude Desktop, Cursor, Codex, and more) write prompts with their own skills, read built-in ACE-Flash prompt-structuring guidance, convert single prompts or 10-track album markdown files deterministically, generate tracks, monitor live hardware telemetry and generation progress, manage tags/albums, and export audio through a windowless stdio bridge — with 1-click config copy, instant token reset, destructive-action guardrails, and live UI mirroring.
- **Lossless export:** Save finished tracks as uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** with Windows-safe filenames (zero GPL/LGPL encoders bundled).

---

## Requirements

- **PC:** 64-bit Windows PC (x86_64 CPU with AVX2 support)
- **OS:** Windows 10 (64-bit) or Windows 11 *(Microsoft Edge WebView2 runtime is installed automatically if not already present)*
- **GPU:** Vulkan-capable GPU (Intel Arc, AMD Radeon, or NVIDIA GeForce with current graphics drivers) recommended; automatic CPU fallback works without a GPU
- **Memory:** 16 GB system RAM or more recommended *(Memory Saver is enabled automatically on 16 GB-class PCs)*
- **Storage:** ~8 GB free disk space for the Q8 model (~6.8 GB) or ~6 GB for the Q4 model (~4.9 GB), plus room for your songs *(1 GB safety headroom is verified before download)*

---

## Installation

1. Go to [Releases on narwhallice-windows](https://github.com/MushroomFleet/narwhallice-windows/releases) and download either installer:
   - **`narwhallice_<version>_x64-setup.exe`** *(recommended — per-user NSIS installer; installs cleanly with no administrator UAC prompt)*
   - **`narwhallice_<version>_x64_en-US.msi`** *(standard Windows Installer package)*
2. Run the downloaded installer. Because preview builds are unsigned, Windows SmartScreen may show *"Windows protected your PC"* — click **More info → Run anyway** to continue.
3. Launch **narwhallice** from the Start Menu.

---

## First-Run Setup

When you launch **narwhallice** for the first time, the setup screen displays your PC's detected system memory and available disk space and checks the public model hub for available weights:

| Model Tier | Approximate Size | Best For |
| --- | --- | --- |
| **Q8** | ~6.8 GB | Highest audio fidelity *(recommended when disk/memory allow)* |
| **Q4** | ~4.9 GB | Smaller footprint and lower peak memory usage |

- Click **Download** on your preferred tier. Progress shows live percentage, byte count, and transfer speed.
- **Resumable & verified:** If a download is paused, cancelled, or interrupted by a dropped connection, partial progress is preserved and resumes cleanly. Every model file is verified against its SHA-256 checksum before activation.
- Once installed, the bundled inference engine loads automatically (without flashing a console window) and the top-bar badge switches to **Ready · Q8/Q4 · VULKAN** (or your active compute backend).
- You can download the other tier, switch your active model, or delete an inactive model file anytime in **⚙ Settings**.

---

## Using the Studio

**narwhallice** is organized into four top-bar views — **Studio**, **Library**, **Tag Manager**, and **MCP Seat** — with a persistent bottom **Player Bar** so your music keeps playing uninterrupted as you switch tabs or write new prompts.

### 1. Composing & Generating Music

In the **Studio** tab, use the left **Compose** panel:

1. **Describe the music** (up to **4,096 Unicode code points** combined across caption and optional section tags): Specify style, instrumentation, mood, and tempo — or click one of the four built-in genre starter presets to get started quickly. A live code-point counter warns as you approach the limit without ever silently cutting off your prompt. *(narwhallice generates instrumental music only; sung lyrics and vocals are excluded by design.)*
2. **Optional Musical cues & structure:** Expand **Musical cues & structure** to specify **BPM** (`30`–`300`), **Key / Scale**, **Time signature**, or an optional tags-only **Section structure (`Lyric` slot)** (bracketed markers like `[Intro]`, `[Verse]`, `[Chorus]`, `[Outro]` with zero sung words, keeping generation strictly instrumental while letting you run A/B structure experiments).
3. **Choose track length:** Drag the slider from **10 seconds to 10 minutes** in 5-second steps. A live **synthesis window** indicator next to the slider shows whether your track fits in a single window (`≤ 30 s`, fastest) or spans multiple overlapping windows. On 16 GB-class PCs, an advisory also appears for longer tracks.
4. **Choose a Seed:** Keep **Random** for a fresh take each time, or pick **Fixed** (`0` to `4294967295`) to reproduce a track or test small prompt tweaks.
5. **Advanced controls (optional):** Expand **Advanced** to adjust:
   - **Loop depth** (`1`–`3`): iterative passes through the model's shared core
   - **Diffusion steps** (`1`–`50`)
   - **Sampler:** `ab3` or `euler`
   - **Pre-audio score planning:** optional toggle before audio synthesis
   - **Reset to defaults:** one-click return to baseline settings
6. Press **Generate** (or `Ctrl+Enter`). While generating, an inline **Generation Progress Card** shows:
   - Live synthesis phase (`Preparing` → `Loading weights` → `Planning` → `Composing` → `Diffusion` → `Decoding audio` → `Saving`) and current synthesis window (`Window k/N`)
   - Determinate `0% → 100%` progress bar, decoded audio seconds rendered vs. target duration, elapsed time, and rolling **ETA**
   - Live **Engine GPU % vs. Other apps GPU %** and system RAM usage
   - Historical **pace delta pill** (`On pace`, `% faster`, or `+N% slower`) and actionable bottleneck alerts if another app is starving your GPU
   - A **Stop** button that immediately cancels the job, discards the incomplete entry, and reloads the engine cleanly

### 2. Song Library, Playback & Lossless Export

Every generated track is saved locally in your library along with the exact prompt, seed, compute backend, and synthesis parameters that produced it:

- **Listen, scrub & add to playlists:** Click any track to open the **Song Detail** pane with synchronized **Play / Pause** controls wired to the shared bottom **Player Bar** (so two tracks never overlap) and a **`+ Playlist`** menu to drop tracks into any custom playlist.
- **Rename inline:** Click the track title to edit and save a custom name (1–120 characters).
- **Use these settings:** Load a saved song's exact prompt, musical cues, optional section tags, duration, fixed seed, and advanced parameters back into **Compose** to reproduce or vary it.
- **Export WAV / FLAC:** Save any completed track as uncompressed 16-bit 48 kHz stereo **WAV** or lossless **FLAC** via the native Windows save dialog with Windows-safe default filenames. Exports write atomically so incomplete files never appear at the destination.
- **Show in File Explorer & Delete:** Reveal saved or exported audio directly in File Explorer, or remove unwanted tracks using a two-step confirmation so accidental clicks never delete music.

### 2b. Music Library Tab (Album Gallery, Playlists, Player Bar & Batch Export)

Switch to the **Library** tab for dedicated listening, playlist curation, and one-click album export:

- **Album Gallery:** Displays every atomic-tag album (plus **Untagged**) as a color-coded generative cover card with track count, total duration, quick **▶ Play**, and a per-album **Export ▾** menu. Click any card to open **Album Detail** with chronological Track `01..N` ordering (or sort by Newest / Title A–Z), **▶ Play Album**, **+ Add album to playlist**, **Export Album ▾**, and **Open in Studio ↗**.
- **Ordered Custom Playlists:** Switch to **Playlists** inside **Library** to create custom multi-album mixes (independent from atomic tags — deleting a playlist never deletes your songs). Rename playlists inline, pick from 8 color swatches, reorder tracks with **↑ / ↓**, or remove individual tracks. Add single tracks or full albums via **`+ Playlist`** from Albums, Studio, or the Player Bar.
- **Persistent Bottom Player Bar:** Stays docked across all four tabs whenever audio is loaded, offering **⏮ Previous** (restarts the track after 3 seconds, or jumps back), **▶ Play / ⏸ Pause**, **⏭ Next**, **Repeat** cycling (`↻ Off` → `↻ All` album/playlist loop → `↻ 1` single-track loop), interactive scrub bar, volume/mute, **`+ Playlist`**, and `Alt+←` / `Alt+→` track-skip shortcuts.
- **One-Click Album & Playlist Export:** Click **Export ▾** on any album or playlist to choose **Export WAV** or **Export FLAC** straight into `%USERPROFILE%\Music\<Album Name>\` (or **Choose folder…** to pick another destination). Tracks are saved atomically as zero-padded files (`01 - Track Title.flac`), existing files are safely preserved with `(2)` auto-numbering, live progress shows while encoding, and **Show in File Explorer** opens the exported album folder immediately.

### 3. Atomic Tags, Collapsible Albums & Tag Manager

Instead of fragile comma-separated text strings, **narwhallice** uses **atomic tags** — standalone labeled records similar to Gmail labels applied to music tracks and albums:

- **Tagging a track (Song Detail):**
  - Click `+ Add tag…` to pick an existing tag or type a brand-new tag name (1–40 characters) and press `Enter`. New tags are **automatically registered in Tag Manager** and attached to the song in one step.
  - Click `×` on any tag pill to detach just that tag without disturbing any sibling tags (the tag stays available in Tag Manager).
- **Collapsible Albums vs. All Songs:**
  - Switch between **Albums** (collapsible per-tag sections plus an **Untagged** section) and **All Songs** (flat newest-first list).
  - Multi-tagged tracks appear inside **each** matching album. Collapse states persist across sessions, and **Expand all / Collapse all** toggles every album at once.
- **Multi-tag Filtering & Search:**
  - Click one or more tag filter pills in the Library bar. Selecting multiple tags defaults to **Match: All (AND)** with a one-click toggle to **Match: Any (OR)**, plus a mutually exclusive **Untagged** filter.
  - Use the search box to filter in real time across track titles, prompt descriptions, and attached tag names.
- **Tag Manager Tab:**
  - Create tags with one of **8 curated dark/light accessible color swatches**, change colors anytime, search or sort (`Name A–Z`, `Most used`, `Newest`), and click a tag's song count to jump straight to that album in **Studio**.
  - **Rename** a tag inline and every track pill, filter chip, and collapsible album header updates immediately without touching any other tag.
  - **Delete** a tag (two-step confirmation) to strip only that tag from every track that carries it while leaving all sibling tags completely intact.

### 4. Live Hardware PerfMon & Slowdown Diagnostics

Local GPU music generation is sensitive to competing 3D/WebGL apps, browser tabs, games, and memory pressure. **narwhallice** surfaces real-time hardware feedback with zero administrator privileges required:

- **Top-bar PerfBadge (`GPU % · RAM %`):** Displays a live status dot (`green` healthy, `amber` warning, `red` critical). Click it to open the **Performance Monitor** popover showing:
  - **Engine GPU** utilization and GPU memory used by `narwhallice`
  - **Other apps GPU** utilization with the **top competing app name** (automatically resolving WebView2 host applications instead of a generic helper name)
  - **System RAM** bar, **Engine RAM** footprint, **Memory pressure** status, and your **Best pace** across completed runs
- **Dual slowdown delta indicators:**
  - **Live GPU contention alerts** trigger immediately — even on your very first run — when competing apps steal significant GPU share, reporting the culprit app name and estimated slowdown multiplier (for example, *`GPU contention (~5.4× slower)`*) so you know immediately what to close.
  - **Historical pace delta (`On pace` / `% faster` / `+N% slower`)** compares live generation progress against your fastest prior completed run for the same model and compute backend to catch thermal throttling, power-saver throttling, or background load.

### 5. Settings & Diagnostics (`⚙ Settings`)

- **Model:** Switch between installed Q8/Q4 models, download the second tier, or delete an inactive model file to reclaim disk space.
- **Performance:**
  - **Compute device:** Choose **Automatic (recommended)** — which picks discrete GPU, then integrated GPU, then CPU — or explicitly pin any detected Vulkan/CPU device and click **Refresh devices** to re-scan hardware.
  - **Memory saver:** Enabled automatically on PCs with 16 GB RAM or less; on 24 GB+ systems, displays a factual note that tiled decoding trades speed for lower memory if checked.
  - **CPU threads:** Set `0` for automatic selection or an explicit thread count up to `64`.
- **Engine & Diagnostics:** Manually **Restart engine**, inspect the live **Engine log**, or **Open data folder** in File Explorer (`%APPDATA%\dev.narwhallice.studio\`).

---

## Using the Built-In MCP Operator Seat

**narwhallice** includes an opt-in **MCP Operator Seat** so external AI agents and MCP-compatible harnesses (such as **Antigravity**, **Claude Desktop**, **Cursor**, or **Codex**) can operate the studio alongside you — writing rich music prompts with their own skills, generating tracks locally on your PC's GPU, inspecting live PerfMon telemetry and generation progress, organizing outputs into atomic-tag albums, and exporting finished audio.

### Quick Setup (4 Steps)

1. Open **narwhallice** and click the **MCP Seat** tab (or click the top-bar `MCP Off` pill).
2. Check **Enable MCP Operator Seat** — the local loopback server starts (`127.0.0.1` only; never exposed to the network) and the top-bar pill turns green (**MCP Ready**).
3. Click **1-Click Copy MCP Config**.
4. Paste the copied JSON into your MCP harness configuration (for example, Antigravity's `mcp_config.json`, Claude Desktop's `claude_desktop_config.json`, or Cursor's MCP settings) and reload your MCP servers:

```json
{
  "mcpServers": {
    "narwhallice": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\narwhallice\\narwhallice.exe",
      "args": ["--mcp-bridge"],
      "env": {
        "NARWHALLICE_MCP_TOKEN": "<your-copied-token>"
      }
    }
  }
}
```

*(**1-Click Copy MCP Config** fills in your exact installed executable path automatically — `%LOCALAPPDATA%\narwhallice\narwhallice.exe` for the per-user NSIS installer or `C:\Program Files\narwhallice\narwhallice.exe` for the MSI installer.)*

> **How the windowless bridge works:** Your MCP harness launches the installed **narwhallice.exe** binary with `--mcp-bridge`. In bridge mode, it runs strictly as a lightweight headless stdio process — **no extra window, no console flash, no taskbar icon, and no Node/Python runtime needed** — forwarding authenticated MCP JSON-RPC 2.0 requests to your running **narwhallice** app over local loopback. Keep **narwhallice** open with **MCP Operator Seat** enabled whenever an agent is using it.

### What Connected Agents Can Do (45 Built-In Tools + Built-In Guidance Resource)

Every interactive control in **narwhallice** is available as a typed MCP tool, plus a built-in **`narwhallice://guidance/ace-flash-structure`** MCP resource explaining ACE-Flash section structuring, and agent actions mirror live in the app window so you can watch the studio update in real time:

- **Status, Telemetry, Settings & Engine:** Inspect seat/engine/system readiness, live hardware PerfMon metrics (`perf`) and active `generationProgress`, detected compute devices, ACE structure seat defaults, read or update Settings (`activeModel`, `memSaver`, `threads`, `backend`, `device`), check/download/cancel models, restart the engine, inspect engine logs, and open the data folder.
- **ACE-Flash Structure & Endless-Album Conversion:** Read built-in structuring guidance (`get_ace_structure_guidance` or MCP resource `narwhallice://guidance/ace-flash-structure`), deterministically convert single prompts (`convert_ace_structure`) or 10-track album markdown plans (`convert_endless_album` with `fixed`, `per_track`, or `spread` duration strategies) while preserving your original description verbatim, enforcing strict karaoke defaults (with optional textural voice cues inside bracket tags), and fitting within the exact 4,096 code-point limit. Configure **ACE structure conversion** (`Off` / `Guidance` / `Auto`), default placement (`caption_prefix`, `lyric_skeleton`, or `structure_line`), and default album target duration right inside the **MCP Seat** tab.
- **Compose & Non-Blocking Generation:** Mirror parameters, musical cues (`bpm`, `keyscale`, `timesignature`, tags-only `lyrics`), or built-in genre presets into the live Compose panel, start generation (`generate_song`, with optional `tags` auto-registered in Tag Manager), cancel a running generation, and await completion with `wait_for_song` (returning live progress and active bottleneck alerts on poll timeout, or optional inline `wait: true` for short clips) so long local renders never trigger MCP client tool timeouts.
- **Library, Albums, Playlists, Playback & Batch Export:** List and filter songs (`AND` / `OR` / `Untagged` + text search), read collapsible album groupings, create/rename/recolor/reorder/delete ordered playlists (`list_playlists`, `create_playlist`, `update_playlist`, `add_to_playlist`, `remove_from_playlist`, `delete_playlist`), batch-export entire albums or playlists (`export_album`, `export_playlist`) as numbered WAV/FLAC files straight into your Music folder, control the bottom Player Bar live (`control_playback`), inspect track metadata, rename songs, recall song settings, reveal files in File Explorer, and export single **WAV** or **FLAC** files.
- **Atomic Tags & Live UI Navigation:** List, create, rename, recolor, attach, and detach atomic tags; switch tabs (`Studio` / `Library` / `Tag Manager` / `MCP Seat`), jump directly to any Album or Playlist, toggle `Albums` vs. `All Songs`, apply Library filters, and select tracks live.

### Example Prompts to Give Your AI Agent

Once connected, try asking your agent:

- *"Check narwhallice seat status and tell me which GPU backend, model, and live GPU/RAM load are active."*
- *"Convert this 10-track endless-album markdown file into ACE-Flash structured prompts targeting 30 minutes total, then generate Track 1 and tag it under 'Album' and 'Night Drive'."*
- *"Compose a 60-second dreamy synthwave track at 104 BPM in D minor with analog arpeggios and gated drums, wait for it to finish, and export it as FLAC to my Music folder."*
- *"Show me all tracks tagged 'Lo-Fi' in narwhallice, load the settings from the newest one, and generate two new seed variations."*
- *"Rename the 'Drafts' tag to 'Archive' and color it slate."*

### Safety & Security Controls

- **Local loopback only:** The MCP endpoint listens strictly on your PC's local loopback interface and requires the per-installation bearer token.
- **Destructive tools disabled by default:** Deleting songs, tags, or model files is blocked over MCP unless you explicitly enable **Allow destructive tools** in the **MCP Seat** tab *and* the agent passes `confirm: true`.
- **Instant Reset Token:** Click **Reset token** (two-step confirmation) to rotate the credential immediately and revoke all previously copied harness configs until you copy the new config.
- **Live Activity Feed:** Watch every tool call in real time inside the **MCP Seat** tab (last 50 calls with timestamp, pass/fail status, duration, and summary) and see when an agent is active via the top-bar **MCP Active** pill.

---

## Capabilities & Limits

| Capability | Limit / Specification |
| --- | --- |
| **Music scope** | Instrumental music only (optional tags-only section markers & opt-in wordless textural voice cues; no sung lyrics, vocals, audio-to-audio covers, or score editing) |
| **Compute acceleration** | Automatic Vulkan GPU selection (Intel Arc, AMD Radeon, NVIDIA) with automatic CPU fallback and manual device selector |
| **Hardware telemetry** | Zero-privilege live GPU utilization & per-app attribution (Windows PDH), system/engine RAM, memory pressure, and historical pace delta |
| **Prompt budget** | Up to 4,096 Unicode code points combined across caption + optional tags-only lyric slot (4,061 max with default instrumental slot; preserved byte-for-byte) |
| **Musical cues** | Optional BPM (`30`–`300`), standard major/minor key/scale, and time signature (`2/4`–`12/8`) |
| **Track duration** | 10 seconds to 10 minutes (5-second steps, with live synthesis-window count display) |
| **Concurrency** | 1 active generation at a time; 1 active model download at a time |
| **Seed range** | Random, or fixed integer `0` to `4294967295` |
| **Advanced controls** | Loop depth `1`–`3`; diffusion steps `1`–`50`; sampler `ab3` or `euler`; optional pre-audio score |
| **Song title length** | 1 to 120 characters |
| **Atomic tags & playlists** | Atomic tags (1–40 chars, 8 swatches); persistent ordered custom playlists (1–60 chars, 8 swatches, multi-album mixes) |
| **Export formats** | Uncompressed 16-bit stereo 48 kHz WAV and lossless FLAC — single track or numbered batch Album/Playlist export directly into your Windows Music folder (no GPL/LGPL encoders) |
| **MCP Operator Seat** | Local loopback only; 45 typed MCP tools + 1 built-in guidance resource; `Off`/`Guidance`/`Auto` ACE structure modes; rolling 50-entry activity log; destructive tools off by default |
| **CPU thread override** | `0` (automatic) to `64` |

### Planned Capabilities

- Streaming audio playback during generation (listen before a track finishes)
- Multi-prompt generation queue
- One-click seed variations (batch of consecutive seeds from one song's settings)
- Authenticode Windows code signing (to eliminate SmartScreen warnings on unsigned preview installers)

---

## Privacy, Accessibility & Licensing

- **Privacy:** All inference, library storage, tagging, hardware telemetry, playback, and export stay on your PC. No accounts, external telemetry, or cloud APIs are used.
- **Accessibility:** Full keyboard navigation across library lists and tabs, modal focus trapping in Settings, live-region status and progress announcements, WCAG AA contrast across automatic Windows light and dark themes, and reduced-motion support.
- **Model License:** **narwhallice** downloads ACE Music v1 Flash weights directly from the public model hub under the **ACE Music v1 Flash Community License Agreement** (linked during first-run setup). Generated music requires visible attribution to [ACE Music](https://acemusic.ai) (displayed in the app footer), restricts other use of the ACE Music name, and prohibits using the model or its outputs to train other AI models. Please review the license terms before redistributing generated outputs.
- **Permissive Audio Export:** All bundled audio export functionality uses permissively licensed codecs with zero GPL or LGPL dependencies.

---

## Citation

If you use **narwhallice** in your creative work or research:

```bibtex
@software{narwhallice_windows,
  title = {narwhallice for Windows: a local Vulkan-accelerated instrumental music studio with live hardware PerfMon, atomic tagging, and MCP Operator Seat},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/narwhallice-windows},
  version = {0.1.8}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
