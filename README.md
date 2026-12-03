# Claude Work Visualized

A Claude Code mod that turns Claude's file operations into a **live, animated map of your project**.
A sidebar pane shows the project tree and animates every file as Claude reads, edits, creates or
deletes it, so you can see at a glance where Claude is working right now.

<p align="center">
  <img src="docs/media/demo.gif" alt="The work map following Claude through a session: reading two files, editing one, creating a component, editing an index, deleting a file, then the completion card" width="446">
</p>

## Features

- **Live file tree:** the project is scanned when the session starts and rescanned every 1.5 s, so
  changes made by scripts, builds or your editor show up too.
- **One look per operation:** each of read, edit, create and delete has its own colour, glyph and
  animation, so you can tell them apart without reading labels.
- **Current file:** the file Claude is on right now gets the strongest animation, a `▌` marker, a
  tinted row and a `◂ editing` label.
- **Path to the current file:** the tree guides and parent folders light up along the way down
  to it, weaker the further up they are.
- **Fading trail:** files Claude has touched stay marked and fade back to normal over about 60 s.
- **Prompt line:** shows what Claude is doing, on which path, for how long, with a blinking
  cursor.
- **Remote work:** commands run over `ssh`, and files copied with `scp` or `rsync`, show in the
  tree under a folder per host (`deploy@web1:/etc/nginx/…`, `~` for the remote home), heredoc
  scripts and `for` loops included. While Claude works on a host, the header names it:
  `work-map ~/project → deploy@web1`.
- **Code view:** each `Edit` and `Write`, and each file a shell command changes (`sed -i`, `>`,
  `tee`, or a script that rewrites a file it names), is replayed as keystrokes next to the tree: replaced
  lines turn red and fold away, new lines type in behind a caret, small changes are selected,
  backspaced and retyped in place, and gutter marks stay for a while after. Long lines wrap, the
  view scrolls smoothly to the caret, and code is highlighted per language (about 60, through
  Prism) in Tokyo Night colours.
- **Live thinking:** Claude's thinking types itself out under the prompt line at a pace you can
  read (a wave of dots and a seconds count hold its place until the words arrive), with a blinking cursor, in up to 12 lines. Scroll over it to read back. It stays until 20 s
  after the turn ends. Needs `"showThinkingSummaries": true` in
  `~/.claude/settings.json`: without it Claude Code receives thinking with no text.
- **Git graph:** when Claude runs `git` or `gh`, a small branch graph appears under the prompt
  line: checkouts move the `◉` HEAD marker, new commits pop in, merges light up the joining lines,
  pushes and pulls count commits ahead and behind, the prompt line names the action as it runs
  (`❯ committing Add notes 0.4s`) with the commit's message waiting green above HEAD, and
  `gh pr create` / `gh pr merge` show a PR card for 20 s, then just `#7 open` in the graph's title
  (`/prs` hides them). It stays for a minute after the last git command.
- **Completion card:** when a turn ends, a card shows how many files were viewed, edited, created
  and deleted, as filling bars.
- **Terminal style:** only one-cell glyphs and box-drawing characters, up to 30 fps while anything
  moves, and idle when nothing does.

## Usage

| Command | What it does |
| --- | --- |
| `/watch` | Turns the work map on or off (opens or closes the pane). The choice is remembered across sessions. |
| `/diffs` | Switches edit results in the chat between one line and the full diff. The choice is remembered across sessions. |
| `/prs` | Shows or hides pull requests in the git graph. The choice is remembered across sessions. |

- When it's on, the pane opens by itself at session start once the terminal is at least 144
  columns wide. `/watch` opens it at any width.
- Closing the pane by hand also turns watching off. The next `/watch` reopens it.
- While a tool runs, the status line also shows the current operation, e.g. `± edit src/app.ts`.
- While the pane is shown, an edit's result in the chat is one line (`± Edited src/app.ts +3 -1`),
  since the pane replays the diff. With the pane closed, or after `/diffs`, the full diff shows.
- Scroll over the code view (mouse wheel, touchpad, or the arrow and page keys while the pane is
  focused) to move through the whole edited file; changed lines keep their gutter mark. Claude's
  next edit brings the view back to following it.

## Visual language

| Glyph | Operation | Colour | While running | After |
| --- | --- | --- | --- | --- |
| `◉` | read | blue | a band of light sweeps across the name | `✓`, colour fades |
| `±` | edit | orange | a ripple runs along the name, then a blinking cursor `▏` | `✓`, colour fades |
| `+` | create | green | the name types itself in, then glows | settles into the tree |
| `✗` | delete | red | red pulse | highlight → damped shake → removed letter by letter |

<table>
  <tr>
    <td align="center"><img src="docs/media/read.png" alt="Reading: a band of light sweeps across session.ts" width="300"><br><sub><b>Reading</b>: the scan band sweeps the name</sub></td>
    <td align="center"><img src="docs/media/edit.png" alt="Editing: session.ts pulses orange, with the lit path from src/ down to it" width="300"><br><sub><b>Editing</b>: ripple, cursor and lit path</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/media/create.png" alt="Creating: UserProfile.tsx types itself into the tree" width="300"><br><sub><b>Creating</b>: the name types itself in</sub></td>
    <td align="center"><img src="docs/media/delete.png" alt="Deleting: legacy.ts flashes red before it leaves the tree" width="300"><br><sub><b>Deleting</b>: red pulse, then shake and dissolve</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/media/complete.png" alt="The completion card: 3 viewed, 2 edited, 1 created, 1 deleted, with bars" width="300"><br><sub><b>Task complete</b>: the trail of the turn and its summary</sub></td>
  </tr>
</table>

<sub>The GIF and screenshots are rendered from the plugin's own drawing code (`hooks/model.ts`) by
[`scripts/render-media.mjs`](scripts/render-media.mjs), so they show exactly what the pane draws,
frame by frame.</sub>

See [docs/visual-language.md](docs/visual-language.md) for the full timelines and colours.

## Installation

### Requirements

- [Claude Code](https://claude.com/claude-code) with function-hooks plugins, tested on **2.1.288**. The
  function-hooks API is in early access and may change between releases.
- A terminal at least **144 columns wide** for the pane to open on its own as a sidebar. It opens
  at any width with `/watch`.
- A dark terminal theme is recommended; the colours are tuned for one.

### Option 1: install from the marketplace (recommended)

This repository is also a Claude Code plugin marketplace. Inside Claude Code, run:

```
/plugin marketplace add GrzeskoByte/claude-work-visualized
/plugin install work-visualized@claude-work-visualized
```

Or from your shell:

```sh
claude plugin marketplace add GrzeskoByte/claude-work-visualized
claude plugin install work-visualized@claude-work-visualized
```

Restart Claude Code (or start a new session) and the work map loads. Run `/watch` if the pane
doesn't open by itself.

To update to the latest version:

```sh
claude plugin marketplace update claude-work-visualized
claude plugin update work-visualized@claude-work-visualized
```

To remove it:

```sh
claude plugin uninstall work-visualized@claude-work-visualized
claude plugin marketplace remove claude-work-visualized
```

### Option 2: run from a local clone

Useful for trying it once or for working on the mod itself:

```sh
git clone https://github.com/GrzeskoByte/claude-work-visualized.git
claude --plugin-dir ./claude-work-visualized
```

`--plugin-dir` loads the plugin for that session only, and reloads it whenever you save a file. To
load it in every session without installing it, add the folder's absolute path to
`CLAUDE_CODE_PLUGIN_DIRS`, either in your environment or in the `env` block of
`~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_PLUGIN_DIRS": "/home/you/claude-work-visualized"
  }
}
```

### Check that it works

1. Start Claude Code in any project and run `/watch`. The pane should show
   `✶ work-map ~/<your project>` and the project tree.
2. Ask Claude to read or edit a file. That file should light up as Claude works on it.

If nothing appears, start Claude Code with `claude --debug`. The debug log names the plugin and the
reason whenever a hook fails or the module doesn't load.

## Project layout

```
claude-work-visualized/
├── .claude-plugin/
│   ├── plugin.json              plugin manifest
│   └── marketplace.json         lets the repo be added as a marketplace
├── hooks/
│   ├── hooks.json               names the hooks module
│   ├── register.tsx             hooks: tool calls, scanning, /watch, timers, the pane
│   ├── model.ts                 pure logic: command parsing, scan diffs, the animation engine
│   ├── code.ts                  pure logic of the code view: line diff and edit replay
│   ├── vendor/prism.js          Prism syntax highlighter, bundled as one module
│   ├── work.test.tsx            tests
│   └── code.test.tsx            tests of the code view
├── types/index.d.ts             types for the data the mod keeps in session state
├── docs/                        documentation
│   └── media/                   README screenshots and GIF
├── scripts/render-media.mjs     renders docs/media from the drawing code
├── LICENSE
└── README.md
```

## Documentation

- [Architecture](docs/architecture.md): how tool calls become animations
- [Visual language](docs/visual-language.md): glyphs, colours and every timeline
- [Development](docs/development.md): testing, type-checking and changing the mod

## Limitations

- **Shell commands:** files touched by `rm`, `mv`, `cp`, `touch`, `mkdir`, `cat`, `sed -i`, `>`
  and similar are recognised by reading the command text. Anything else is caught by the rescan
  after the command and shown as finished, without a "running" phase.
- **Changes made outside Claude:** they show up too, animated as if Claude had made them, but the
  completion card counts only what Claude's own tool calls changed.
- **Skipped folders:** `node_modules`, `.git`, `dist`, `build`, caches and virtual environments
  are left out of the tree.
- **Code view:** a shell command's change is replayed only for files the command names, up to 4
  per command; a script that changes files it doesn't name shows in the tree only. Files over 256 KB are skipped, and one replay shows at
  most 80 lines.
- **Size limit:** a scan covers at most 2,000 entries, 12 levels deep.
- **Colours:** tuned for dark terminal themes.

## More by Grzegorz Sierocki

Find all my work at [sierock.com](https://sierock.com/).

- [Equivaleat](https://equivaleat.sierock.com/): find food swaps that fit your allergies and diet
- [Local Transcriber](https://transcript.sierock.com/): record meetings and transcribe them on your own device
- [Git Wiki Integration](https://github.com/GrzeskoByte/obsidian-gitlab-wiki-integration): edit and sync GitLab and GitHub wikis in Obsidian
- [Claude mode for PM](https://github.com/GrzeskoByte/claude-for-PM): plan sprints and delegate work to agents in Claude Code
- [Claude Gambler](https://github.com/GrzeskoByte/claude-casino): a pixel-art slot machine that spins while Claude works
- [OmaGrid](https://github.com/GrzeskoByte/OmaGrid): keyboard-only mouse control for Omarchy (Hyprland)

## License

[MIT](LICENSE) © 2026 Grzegorz Sierocki
