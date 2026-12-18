<p align="center">
  <img src="assets/icon.png" width="104" alt="wisl">
</p>

<h1 align="center">wisl</h1>

<p align="center">
  <strong>The notebook your agents can read.</strong><br>
  Say a thought and it files itself into plain Markdown that Claude Code and your other agents can read.<br>
  A native app, written in Rust, for macOS. (Windows is on hold for now.)
</p>

<p align="center">
  <a href="https://github.com/slenderongithub/lisn-app/releases/latest"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#privacy">Privacy</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/slenderongithub/lisn-app/releases/download/v0.1.0/lisn-film.mp4">Watch the film</a>
</p>

<br>

<p align="center">
  <img src="assets/canvas-dark.png" alt="wisl's canvas: a living betta fish and one pill to speak or type into" width="920">
</p>

<br>

## What it is

wisl (said "whistle") opens to an empty, living canvas. Speak or type whatever is on your mind. Your voice is turned into text on your own computer (or by wisl Cloud, if you choose it), and Claude files the thought into plain Markdown folders and notes for you: new projects, updated notes, reminders on the right day. Nothing to organise, nothing to lose, and every change can be undone in one step.

<p align="center">
  <img src="assets/filing.png" alt="A thought filed into a new folder, a checklist note and a reminder, with Undo" width="760">
</p>

## Features

- **Made for your agents.** A read-only MCP server lets Claude Code and other agents read your notes. You choose which folders they see. They can never change anything.
- **Speech-to-text that stays home.** NVIDIA Parakeet runs on your machine. Audio never leaves it and is never saved.
- **Your own Claude.** Filing runs through Claude Code with your Pro or Max plan. No API key, no account with us.
- **Plain Markdown.** Your notes are ordinary files in `Documents/WISL`. Open them in anything.
- **Undo anything.** Every change Claude makes is a step you can roll back, and every note keeps its history.
- **A real editor.** Blocks for headings, to-dos, callouts, toggles, tables, code, pictures and files, with links between notes and tags.
- **See your thinking.** A graph of everything, a calendar of dots, a heatmap of your whole year, reminders and search.
- **Built to feel good.** GPU-drawn, with twelve living canvas scenes (six in dots, six in ASCII characters), springs on everything that moves, and calm sound.
- **A lock.** A password, and Touch ID on the Mac.

## Screens

<table>
  <tr>
    <td width="50%"><img src="assets/folders.png" alt="Folders"><br><sub><b>Folders</b> that fan their notes open</sub></td>
    <td width="50%"><img src="assets/note.png" alt="A note"><br><sub><b>Notes</b> in plain Markdown, with links back</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/graph.png" alt="The graph"><br><sub><b>Graph</b> of how everything connects</sub></td>
    <td width="50%"><img src="assets/year-3d.png" alt="The year as a skyline"><br><sub><b>Your year</b>, as a heatmap or a skyline</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/scenes.png" alt="The canvas settings: the Betta scene picked among the ASCII scenes"><br><sub><b>Twelve scenes</b> behind your thoughts</sub></td>
    <td width="50%"><img src="assets/canvas-light.png" alt="Light mode"><br><sub><b>Light and dark</b>, both made by hand</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/search.png" alt="Search"><br><sub><b>Search</b> across every note</sub></td>
    <td width="50%"><img src="assets/lock.png" alt="The lock"><br><sub><b>The lock</b>, a combination dial that rolls to a tick per rule</sub></td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/slenderongithub/lisn-app/releases/download/v0.1.0/lisn-film.mp4">
    <img src="assets/film.png" alt="Watch the film" width="760">
  </a>
  <br>
  <sub>Watch the film (1 min 43 s)</sub>
</p>

## Install

Get the files from the **[latest release](https://github.com/slenderongithub/lisn-app/releases/latest)**.

wisl was called lisn until December 2026. Release 0.1.0 and its film still carry that name; 0.2.0 is the first release called wisl.

**macOS** (Apple Silicon, macOS 14 or later)

1. Open `wisl-0.2.0.dmg` and drag **wisl** onto **Applications**.
2. Open wisl. The app isn't notarized yet, so macOS refuses once: go to **System Settings → Privacy & Security** and press **Open Anyway**. (On macOS 14, right-click wisl → Open also works.)
3. wisl offers to download its speech model (661 MB, once). Allow the microphone when asked.

**Windows** is not part of 0.2.0. The last Windows build is still on the [0.1.0 release](https://github.com/slenderongithub/lisn-app/releases/tag/v0.1.0) (`lisn-0.1.0-windows.zip`, from before wisl Cloud and the new canvas).

**You will also need** [Claude Code](https://claude.com/code), signed in with a Claude Pro or Max plan. Run `claude` once in a terminal and sign in. It is what files your thoughts.

**Shortcut:** `⌥W` on the Mac, from any app, brings wisl forward and starts listening.

## How it works

1. **Say it.** Click the pill and speak, or just type. Parakeet turns your voice into text on your machine.
2. **Send it.** Claude reads your notes and files the thought: a new folder, an updated note, a reminder, a tidy summary.
3. **Check it.** You see each step it took. Undo any of it with one click.

## Under the hood

- **Rust, end to end.** One codebase for both platforms, with a thin native layer for each.
- **[Rune](https://github.com/anomalyco/rune)** for the interface: GPU-rendered, no web view, no Electron.
- **Local speech-to-text** with NVIDIA Parakeet TDT 0.6B, running on ONNX Runtime.
- **MCP** over stdio, so any agent can read your notes: one click connects Claude Code, and a copy-paste line covers the rest.
- **Plain files** for everything you write. wisl keeps its own history and transcripts in a hidden `.wisl` folder beside your notes.

<a id="privacy"></a>

## Privacy

- Your **voice** is transcribed on your computer and is never saved or sent anywhere.
- Your **notes** are plain Markdown files in `Documents/WISL`. They are not encrypted, and the lock screen is a privacy screen, not encryption: anything that can read your files can read your notes.
- To **file** a thought, Claude Code reads the notes it needs. It has no shell and no web access, and can only touch your notes folder.
- **Agents** connected through MCP get read-only access to the folders you choose. Switched-off folders and wisl's own data stay out of reach.
- The only things wisl downloads are its speech model, from one pinned address and checked against its checksum, and the page title and picture for links you paste.

## Checksums

```
bfb49f5c825d95a1859cb420f5de96b7ad1d0f8a47a3f4c0b5f808cc192c2013  wisl-0.2.0.dmg
```

Check on a Mac with `shasum -a 256 wisl-0.2.0.dmg`.

## Status

This is an early release, **0.2**. If anything misbehaves, please [open an issue](https://github.com/slenderongithub/lisn-app/issues).

## Credits

wisl stands on work by others, used under their licenses.

| | |
|---|---|
| [Rune](https://github.com/anomalyco/rune) | UI framework (MIT) |
| [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), ONNX export by istupakov | Speech-to-text (CC BY 4.0) |
| [parakeet-rs](https://github.com/altunenes/parakeet-rs) and [ONNX Runtime](https://onnxruntime.ai) | Runs the speech model (MIT, Apache 2.0) |
| [Inter](https://rsms.me/inter/) | Type (SIL OFL 1.1) |
| [Solar icons](https://www.figma.com/community/file/1166831539721848736) by 480 Design | Interface icons (CC BY 4.0) |

<br>

<p align="center">
  <sub>Made by <a href="https://github.com/slenderongithub">@slenderongithub</a>. wisl is free to download and use.</sub>
</p>
