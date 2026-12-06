# wq-tui

A keyboard-driven six-column board for the terminal. Everything you are
working on lives on one grid; each node opens to its **strategy**, a Markdown
page edited in vim.

Successor to the web-based `workflow-queue`, keeping its grid rules and keymap.

## Run

```sh
mise install        # Go toolchain (see mise.toml)
go build -o wq . && ./wq   # mise.toml sets CGO_ENABLED=0
```

To run it as `wq` from anywhere, link the binary into a directory on your
`PATH` (`~/.local/bin` here; any will do). A link rather than a copy, so
every `go build` takes effect without installing again:

```sh
mkdir -p ~/.local/bin && ln -sf "$PWD/wq" ~/.local/bin/wq
```

If `wq` is still not found, add `~/.local/bin` to `PATH` in your shell's rc
file and open a new shell. (Ubuntu's `~/.profile` adds it by itself once the
directory exists.)

### Windows

Run it in WSL (Ubuntu or similar), from Windows Terminal:

```sh
sudo apt install -y git vim curl
curl https://mise.run | sh          # then follow its hint to activate mise
git clone https://github.com/IkuyaYamada/wq-tui.git && cd wq-tui
mise trust && mise install           # apt's Go is too old for go.mod
go build -o wq .
mkdir -p ~/.local/bin && ln -sf "$PWD/wq" ~/.local/bin/wq   # then wq, in a new shell
```

Keep the data in the Linux home (`~/wq`), not under `/mnt/c`: it is much
faster and the atomic save of board.json behaves as on macOS. `gx` opens the
link in the Windows browser. Switching the input method to ASCII on the board
is macOS only, so turn the Japanese IME off yourself before using board keys
(full-width ｈｊｋｌ are still accepted).

A native build also works (`winget install GoLang.Go Git.Git vim.vim`, then
`go build -o wq.exe .` in PowerShell), but is untested; an exe built on the
machine itself does not trigger the SmartScreen warning a downloaded one does.

Data lives in `~/wq` (override with `WQ_DIR`):

```
~/wq/board.json                 # nodes (title, row, col, done) and edges
~/wq/nodes/<id>/strategy.md
```

Older versions kept a thread of timestamped entries per node in
`nodes/<id>/thread/`; wq no longer reads it and leaves it where it is.

Plain files, so the directory can be a git repo of its own; see
[Backup and other machines](#backup-and-other-machines).

## Card density

When the board grows tall, `zc` draws the cards as blocks and `zo` as
full cards again (like closing and opening a fold in vim):

| Step | A row takes | Card |
| --- | --- | --- |
| full | 5 lines | borders, two title lines (cut short with …; blocks show them whole), the completion comment |
| blocks | 2 lines or more | a shaded block without borders, as tall as its whole title (and the completion comment) |

The next wq starts at the step you left it at. It is a setting of the
machine, not of the board, so it lives outside the data directory, in
`~/Library/Application Support/wq/density` on macOS (`~/.config/wq/density`
on Linux); a "compact" saved by an older wq starts as blocks.
`WQ_COMPACT=1 wq` starts in blocks whatever was left.

```
 スキーマ設計と      2/5   API
 移行の順番                 
   │                  ▼
   └─────────────┐   テスト
                 ▼
 リリース
```

A block is shaded, in a shade that follows a light or dark terminal (also
inside tmux; a theme switched while wq runs shows from the next start); the
cursor, a selection and a connect target colour the whole block. A done
block reads `✓` and is struck through, its completion comment on the line
after the title; the task list's progress and `↗` sit at the right end of
the first line with room for them; when the title fills every line, the
last one is cut short (`…`) to make that room. Edges start right under a block and end
in `▼` just above the target. Frames, necks and session breaks are drawn as on the full
board. Left out: the maturity meter (`K` shows it).

## Keys

| Key | Action |
| --- | --- |
| `hjkl` / arrows | Move the cursor one cell (empty cells included) |
| `w` / `b` | Jump to the next / previous node |
| `/` | Search titles, completion comments and frame titles (case ignored). The cursor jumps to the first match as you type, from the cursor on; `Enter` stays there, `Esc` goes back. The footer shows which match it is (`/schema  2/5`) |
| `n` / `N` | Next / previous match of the last search, wrapping around the board |
| `f` | FOLLOW: walk the edges, however far apart the nodes are. `j` / `k` go to a successor / predecessor (the leftmost of several), `h` / `l` switch to another branch of that step, `Enter` stays where you are, `Esc` goes back to where you started |
| `Ctrl+d` / `Ctrl+u` | Scroll half a screen down / up, moving the cursor with it |
| `Ctrl+e` / `Ctrl+y` | Scroll one row down / up; the cursor stays unless it would leave the screen |
| `zz` / `zt` / `zb` | Put the cursor's row at the middle / top / bottom of the screen (`zt` keeps the lane above it, with its session break, in view) |
| `zc` / `zo` | Draw the cards as blocks / full cards (see [Card density](#card-density)) |
| `gg` / `G` | The topmost node not yet done (leftmost first; the top-left cell when all are done) / last row with nodes |
| `gx` | Open the node's `url:` in the browser (nodes with a link show ↗ on their frame). On a node without one, `gx` asks for it (`url> `), keeps it and opens it; `Esc` gives up |
| `gr` / `gR` | Resume the node's agent session (`session:`), in the directory it ran in. `gr` copies the command (`cd <dir> && codex resume <id>`, or `claude --resume <id>`) to paste into another terminal, so the board stays usable while the agent works; `gR` runs it here, wq stepping aside until the agent exits. On a node without one, `gr` asks for it (`session> `; a pasted `codex resume <id>` works too), keeps it once it is found on this machine and copies the command; `Esc` gives up. Nodes with a session show ↻ |
| `a` | Add a node on the cursor cell (or the nearest empty cell if taken) |
| `o` / `O` | Insert a node directly below / above, taking over the outgoing / incoming edges (A → B becomes A → new → B). A free cell is used as is; if it is taken, off the board, or an edge would turn sideways, an empty row is opened first (like `]` / `[` `Space`) |
| `i` | Rename (or edit `title:` in vim) |
| `m` | Move mode: `hjkl` slides to the next empty cell, `Enter` places, `Esc` cancels |
| `yy` / `p` | Copy the node under the cursor: a dashed ghost then shows where it would go (the empty cell nearest the cursor) and follows the cursor; `p` pastes a copy there (title, url and strategy; open, no edges) and moves onto it, letting the copy go (one paste per `yy`); `Esc` lets it go without pasting |
| `yo` | Copy the node as its sequel, for work that ran long and stops for now: a ghost follows the cursor, and `Enter` or `p` places the copy (strategy included) on the cursor's cell when it is empty, else right under the cursor's node, opening a row there when the cell is taken (the ghost then shows in the gap). Placed under the node itself it takes the node's outgoing edges, as `o` does. It is numbered `… #2` (the node itself being the first round), connected from the node and in its frame; `Esc` gives up. The sequel of a sequel counts on, `… #3`, so a long run shows; a card cutting the title short keeps the number in view |
| `yp` | Copy the absolute path of the strategy.md under the cursor (the frame's when one is selected) to the clipboard: pbcopy / clip.exe / wl-copy / xclip / xsel, or OSC 52 over ssh or when none is found. Works on a stale board too |
| `v` / `V` | Visual mode: select a block of cells / whole rows; `m` moves the selection together, `d` deletes it, `=` organizes it |
| `c` | Connect mode: `hjkl` picks a target, `Enter` toggles the edge (either end works; edges always point down) |
| `Space` | Complete: asks for a comment (`Enter` completes, `Esc` cancels), keeps it with the time of completion and shows it in green on the card's second line (the title shrinks to one line; the card keeps its size). A node in focus leaves it. On a done node it reopens right away and drops the comment |
| `Enter` | Open the node's strategy in vim, full screen |
| `F` | Put the node in focus, at the end, or take it out (see [Focus](#focus)) |
| `K` | Preview the node beside its card, read-only: when it was completed and the comment, if done, then the strategy. It follows the cursor; `Ctrl+d` / `Ctrl+u` scroll it, `K` / `Esc` close it. For quick fixes without vim, `i` edits the strategy body in place: `Enter` is a new line, `Esc` (or `Ctrl+s`) saves and closes, `Ctrl+c` throws the changes away (asking once if anything changed) |
| `x` | Delete the node under the cursor. What went through it is bridged: A → B → C becomes A → C, and with branches every node before it is connected to every node after it (skipping pairs already joined some other way) |
| `dd` / `D` | Delete the cursor's row, nodes included, pulling the rows below up |
| `[` `Space` / `]` `Space` | Open an empty row above / below the cursor's row (rows below move down; the cursor stays on its node) |
| `-` | Draw a session break under the cursor's row, with an optional label ("今日はここまで"); `-` on a row that has one removes it |
| `M` | Pick up the session break under the cursor's row: `j` / `k` move it to another gap (hopping over taken ones), `i` edits its label, `x` deletes it, `Enter` places it, `Esc` puts it back |
| `R` | Reload board.json after another wq changed it |
| `u` / `Ctrl+r` | Undo / redo |
| `q` | Quit |

New nodes ask for a title right away; `Esc` on that prompt discards the node.

## Session breaks

A session break is a dotted line in the gap under a row — a stopping point
between phases ("break here", "done for today"). It lives in board.json as
`breaks`, never moves nodes or constrains edges, and stays in its gap when
rows are opened or deleted, and `M` moves it to another gap or relabels it.
A row opened next to a row stays on that row's side of a break: `o` and
`] Space` push a break under the row down along with the rows below, `O` and
`[ Space` leave a break over the row where it is, and `o` / `O` never drop the
new node into a free cell across a break.
The break gets a line of its own below the edge lane, so edges only cross
it straight down and never run along it; the label is placed where no edge
crosses.

## Focus

Focus is the handful of nodes on your mind right now, wherever they sit on
the board. `F` adds the node under the cursor at the end or takes it out;
each card in focus shows its place before its title (`① `, `② `, …), and
`C-j` / `C-k` in a node's vim go round them in that order, skipping
everything in between. Completing a node (`Space`) takes it out of focus;
`F` puts it back if it is still on your mind.
Focus lives in board.json as `focus`, a list of node ids; undo covers it.

Focus takes any number, but past three `F` says so: more than that is
rarely worked on at once.

## Frames

A frame is a line drawn around some nodes to mark them as one meaningful
cluster, say the pieces a node that grew too big was broken into. It has a
title and, like a node, its own strategy (`nodes/<id>/strategy.md`). Frames
live in board.json as `groups` and do not nest.

The line hugs the members, so a frame takes whatever shape they make: an L,
a ring, a column. Members that sit apart are joined by a neck, a thin line
routed through the gaps like an edge, so the pieces still read as one frame:

```
╭─ 設計 ───────────────── 0/4 ─╮
│╭──────────╮  ╭──────────╮    │
││ スキーマ │  │ API      │    │
│╰──────────╯  ╰──────────╯    │
│              ╭────────┬──────╯
│╭──────────╮  │        ╰─────────╮
││ 移行     │  │                  │
│╰──────────╯  │          ╭───────┴──╮
╰──────────────╯          │╭────────╮│
                          ││ 遠い子 ││
                          │╰────────╯│
                          ╰──────────╯
```

Each frame has a color, and new frames take turns through eight (purple,
teal, rose, olive, steel blue, brick, magenta, brown), so neighbouring frames tell apart at a glance; `c` on a
selected frame moves it on to the next. The header's frame name is in the
frame's color.

| Key | Action |
| --- | --- |
| `v` / `V` … `g` | Frame the selection; asks for a title (`Esc` gives up). A selection that takes in members of one frame adds the rest to that frame instead, so one member is enough to point at it; one reaching into two frames is refused |
| `v` / `V` … `u` | Take the selection out of its frames; an empty frame disappears |
| `gs` | Split the node into a frame: the frame keeps its title, url and notes, a first child takes its cell and edges and asks for a title (`Esc` undoes the split) |
| `k` from a member with the frame's line over it | Select the frame (bold); `j` goes back in, `k` again leaves upward |

With a frame selected: `m` moves its members together, `x` removes the frame
(members stay), `Space` completes every member (or reopens them all when
all are done), `i` renames it, `c` changes its color, `K` previews and
`Enter` opens its own notes in vim. Edges stay between nodes: `c` never
connects a frame.
The header line names where the cursor is in full, frame › node, as frame
lines and cards cut long titles short.

A frame follows its members as they move; it never adds columns or
constrains moves and edges. `o` / `O` from a member, and `a` on a member or
on an empty cell the members wall in all round, add the new node to that
frame. Edges cross frames and necks but never run along them; where one
crosses, the frame's line stays whole, unless the edge belongs to the node
under the cursor.

## Maturity meter

A small bar on the left end of a card's bottom border shows how much of its
strategy is written, reread every couple of seconds so edits made outside
wq (another terminal, an agent) show up too, like the task list's progress:

```
╰▄───────────────╯
```

| Bar | Strategy (non-space characters, header excluded) |
| --- | --- |
| none | 0 |
| `▂` | 1–99 |
| `▄` | 100–399 |
| `▆` | 400–999 |
| `█` | 1000+ |

`K` gives the exact number at the top of the preview.

## Organizing

`=` on a visual selection tidies it up without touching any edge. Linked
nodes are re-layered from the selection's top row, each as high as its
predecessors allow (a child lands right under its parent, empty rows close
up), and every row is ordered by the mean column of the predecessors, which
lines chains up vertically and undoes crossings. Unlinked nodes in the
selection and everything outside it stay put. If a full row would push a node
level with or below one of its successors outside the selection, nothing
changes and an error is shown. One `u` undoes it.

## Several wq at once

Running wq in more than one terminal is safe. Each one remembers the
board.json it last read or wrote; when another wq has written it since, the
header shows `⟳ changed in another wq — R to reload` and every key that would
change the board is refused (moving around, `gx`, opening a node and `q` still
work). A save that would overwrite the other wq's change is not written
either. `R` loads the current board.json and clears the undo history, so undo
can never roll back the other wq's work. Strategy files are separate per
node and are not affected; vim's own swap-file warning
covers the same file being open twice.

wq is meant to grow while in use, so an older build is often still open next
to a newer one. Fields in board.json that a build does not know are kept and
written back unchanged, so an older wq never strips what a newer one added.
(Builds from before this change do drop them; restart those once.)

## Backup and other machines

Everything wq knows is in the data directory (`~/wq`, or `WQ_DIR`):
`board.json` and `nodes/`. Nothing else needs copying; the vim layout script
in the user cache directory is rewritten every time a node opens. Copy the
directory and you have a backup; share it and another machine picks up where
you left off.

A private git repository works well: the files are small plain text, so
history and diffs are readable. The board is your own work, so keep the
repository **private**.

First machine, once:

```sh
cd ~/wq
git init
printf 'board.json.tmp\n.DS_Store\n' > .gitignore   # board.json.tmp only exists mid-save
git add -A && git commit -m "wq board"
gh repo create wq-data --private --source=. --push
```

Another machine, once: build wq as in [Run](#run), then

```sh
gh repo clone <you>/wq-data ~/wq   # or anywhere, with WQ_DIR pointing there
```

and set the same `WQ_VIM` / `WQ_IME` there if you use them.

Each session, on whichever machine:

```sh
cd ~/wq && git pull           # before starting wq
wq
cd ~/wq && git add -A && git commit -m sync && git push   # after quitting it
```

Work on one machine at a time. The `⟳ changed in another wq` check only sees
other wq processes on the same disk; it cannot see a commit waiting on
another machine. If you forget to pull and both sides changed `board.json`,
git reports a conflict on pull: keep one side (`git checkout --theirs
board.json` or `--ours`) and redo the few moves by hand, since a hand-merged
board.json can easily end up with two nodes in one cell. Strategy files
rarely conflict, as each node has its own.

A synced folder (iCloud Drive, Dropbox) also works for one person, but on a
conflict it quietly writes a "conflicted copy" of board.json that wq never
reads, so changes can go missing unnoticed; git makes the conflict visible.

## Rules

- Six columns, rows grow downward, one node per cell.
- Three empty rows always follow the lowest node, so there is room to walk
  into and drop new nodes.
- Edges always point to a lower row. Connecting two nodes on the same row
  pushes the target down a row; upward edges are refused.

## Opening a node

`Enter` on a node opens its `strategy.md` in vim, full screen.

| Key | Action |
| --- | --- |
| `ZZ` / `:wq` | Save and return to the board |
| `C-j` / `C-k` | Save and open the next / previous node in [focus](#focus), going round, without leaving vim (each node keeps its undo history; `C-^` and `C-o` work across them too). A node opened from outside focus is in the round too, in front, and so is any other file you open meanwhile (`:e`), right after where you were, until vim ends. Files you want in every round, a running note say, go in `WQ_ROUND_FILES` (paths separated by `:`, `~` for home): they come after the nodes, as such files do. With no other node to go to they do nothing |
| `ZF` | Put this node in focus or take it out (the status line shows `focus ①` while it is in). The board catches up when vim ends; until then the round stays as it began |

A file written by another process while it is in view is noticed once
keys stop for `updatetime`: vim offers to load it again (`W11` / `W12`),
or just does with `autoread` and nothing unsaved.

These keys come from `internal/ui/wq.vim`, embedded in the binary and
sourced with `vim -S`, so they only apply to these sessions. `WQ_VIM`
overrides the vim binary, and `WQ_ROUND_FILES` adds files to every round.

`strategy.md` starts with a small header that carries the node's title and
a link, blank until you fill it in:

```markdown
---
title: 設計
url: https://example.com/design-doc
---

(strategy)
```

Edit `title:` or `url:` and the node picks them up when you leave vim, as one
undoable change (a blank title is ignored; a blank url clears the link).
`gx` on the board then opens the url (`https://` is added to a bare host). `board.json` stays the
source of truth: the header is rewritten with the current title every time
the node opens. Other `key: value` lines you add to the header are kept.

A node worked on with codex or Claude Code can keep that session as
`session: <id>` (paste the id from
`codex resume …`); a new strategy.md comes with a blank `session:` to fill in. wq finds it among `~/.codex/sessions` and
`~/.claude/projects` (or under `CODEX_HOME` / `CLAUDE_CONFIG_DIR`), which
also tells it the directory to resume in; blanking `session:` clears it.

A done node also has `done:` under `url:`, holding its completion comment;
edit it to fix a comment that was cut off or mistyped on the card (a blank
one clears it). Each completion is also logged at the bottom of the file
(`✓ done 2026-10-11 01:49 — comment`), so a comment survives the node being
reopened and done again. A node without a strategy.md gets no file on
completion; `done:` appears when it is first opened.

## Input method (macOS)

Board keys need ASCII, so wq switches the keyboard to the ASCII input source
(e.g. ABC) whenever you are on the board: at start, after returning from vim
or a prompt, when the terminal window gets focus back from another app, and
when a full-width key arrives on the board (the key itself still works:
`ｈｊｋｌ` move as `hjkl`). While typing a title it switches back to the
input method you were using (e.g. Japanese). Set `WQ_IME=off` to leave the
input source alone.

The focus switch needs a terminal that reports focus (Ghostty, iTerm2,
WezTerm, kitty and others do); inside tmux, add `set -g focus-events on`.
In romaji mode the Japanese input method keeps keys to itself until they are
converted, so wq cannot see them; the focus switch is what covers that case.

The switch goes through the Carbon Text Input Sources API, loaded at runtime
with purego, so no cgo is needed. `WQ_IME_LIVE=1 go test ./internal/ime`
checks it against the real input source (and restores it).

## Pushing (private data check)

This repository is public, while wq's data lives in `~/wq`. A pre-push hook
in `.githooks/` keeps the two apart. Enable it once per clone:

```sh
git config core.hooksPath .githooks
```

On every push it looks at the added lines and commit messages being pushed:

1. a mechanical pass for text taken from the wq data directory (titles,
   completion comments, break labels, urls, strategy and thread lines), local
   home paths, e-mail addresses and credential-looking strings;
2. a review by `claude -p` (sonnet, no tools) that answers OK or NG for
   anything that reads like private information.

Either one stops the push with the reason. `WQ_SKIP_REVIEW=1 git push` skips
the Claude review; `git push --no-verify` skips both.
`.githooks/pre-push --check origin/main..HEAD` runs the check without pushing.

