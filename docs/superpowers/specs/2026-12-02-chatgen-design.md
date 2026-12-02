# chatgen — iMessage screenshot generator

## Intent

Turn a plain-text chat script into a sequence of iMessage-style slides (PNGs at
1179×2556) for posting as story-style social content. The user writes the
story — cast, dialogue, scene and time jumps — and chatgen renders believable
screenshots.

Why: the user wants to write chat-fiction (a conversation unfolding across
scenes and time jumps) and needs realistic-looking screenshots without staging
chats by hand in Messages.

## Goals

- One plain-text script produces the whole slide sequence.
- Live preview while editing.
- Export every slide as PNG, zipped, exactly 1179×2556.
- Convincing iMessage look: white chat, blue/gray bubbles with tails, pinned
  header, timestamps, typing indicator, read receipts. **No status bar, no home
  bar** (user decision).
- Multi-character (group) conversations.
- Scene jumps rendered as black title cards.
- Runs locally, offline, no account, no server.

## Non-goals (v1)

- Tapbacks / reactions.
- Photos, links, voice notes, stickers, or any attachments in bubbles.
- AI writing or dialogue generation.
- Video / animated playback.
- Hosting or publishing.
- Cross-platform font fidelity (target: the user's Mac).

## Anti-goals

- Must not look template-y: typography, spacing, colors, and bubble tails tuned
  against real iMessage screenshots.
- Must not require a server, login, or network after install.
- Must not make the writer think about pixels; the script stays plain text.

## Constraints

- Vite static web app, vanilla JS + CSS, no backend.
- Primary target: modern Chrome/Edge on macOS — export fidelity and the File
  System Access API. Safari can preview and export, but Save falls back to a
  download.
- SF Pro via `-apple-system`; macOS supplies the real font.
- Slide canvas: 393×852 pt, exported at 3× = 1179×2556 px.
- Every slide (chat shot or title card) uses the same 1179×2556 canvas.
- No status bar, no home indicator.

## Approaches considered

**A. Client-side web app (chosen).** Vite + HTML/CSS rendering; export via
`html-to-image` at 3× plus `JSZip`. Instant preview, zero runtime setup, no
server. Risk: DOM-to-image export can be fussy about fonts — acceptable since
all elements are ours and we render on macOS.

**B. Local app with Playwright export.** Same UI, PNGs from headless Chromium.
Pixel-perfect, but needs a ~150 MB browser download and a running local server.
Rejected for friction; can replace A's export engine later without changing the
script format.

**C. Plain CLI.** Fastest to build, no preview. Rejected: the work is visual and
iterative.

User picked A.

## The script format

UTF-8 text, extension `.txt`. One file per story. Blank lines ignored. Lines
starting with `#` are comments.

```
# optional comment

title: Ruhani
avatar: data:image/png;base64,…          # optional, set via the UI

--- the coffee shop
time: 9:41 PM

Ruhani: you're the one who spilled my coffee, right?
Me: i said sorry. twice.
Ruhani: sorry doesn't replace a latte
[typing]
Me: coffee tomorrow? my treat
[receipt delivered]

--- two weeks later
time: 11:58 PM

Ruhani: you awake?
```

### Rules

- `title: <text>` — required, header block only. Chat name in the header.
- `avatar: <data-uri>` — optional, header block only. A locally picked image
  embedded as a data URI; the UI's "Set avatar" button writes this line.
  Remote URLs are not supported (offline use and CORS-safe export). When
  absent, render a circular avatar with the contact's/group's initials.
- `--- <text>` — starts a new scene. Text after `---` becomes a black title
  card slide. If empty, no card. Every scene starts on a fresh chat slide.
- The header block ends at the first `---` or the first non-header line.
  Dialogue before the first `---` belongs to an implicit first scene with no
  title card; a script with no `---` is a single scene.
- Inside a scene:
  - `<Name>: <text>` — a bubble. `Me` (case-insensitive) is the user: right,
    blue. Any other name is incoming: left, gray. Everything after the first
    colon is the message verbatim (emoji, punctuation, colons).
  - `time: <text>` — centered gray timestamp divider at this point.
  - `[typing]` — incoming typing-dots bubble.
  - `[receipt delivered]` / `[receipt read]` — small gray receipt under the most
    recent outgoing message. Error if there is none.
  - `[screenshot]` — force a slide break at this point.
  - Anything else — parse error with the line number.
- Reserved header keys: `title`, `avatar`; `time` is reserved inside scenes. A
  character cannot be named any of these. `Me` cannot be a character name.
- Group mode is per scene: two or more distinct non-`Me` speakers in that scene.
  Incoming bubbles then show the sender's name above the first bubble of each
  run. One-on-one scenes show no name labels. The header stacks initials of the
  scene's distinct non-`Me` speakers in first-appearance order (up to three);
  `avatar:` is used for one-on-one headers only, and group headers always use
  initials in v1.

## Slides and pagination

The output is an ordered slide list: title card (when a scene has text) followed
by that scene's chat slides, then the next scene, and so on.

Per scene:

1. Render items in a hidden container fixed at 393 pt wide with the real CSS and
   measure each item's height including its spacing.
2. Pack items greedily into slides. Usable height = 852 − header 44 − bottom
   inset 8 ≈ 800 pt. Never split an item; break before an item that does not
   fit. `[screenshot]` forces a break after the preceding item.
3. Bottom-align each slide's content: the stack is anchored 8 pt above the
   bottom edge, with whitespace above. This mirrors a real screenful — the last
   slide of a scene usually has blank space at the top.
4. A single item taller than the usable height gets its own slide and may clip;
   out of scope to solve better.
5. Empty scene with a card renders just the card.

Example output for the script above:

```
slide 1  [black card]  the coffee shop
slide 2  [chat]        Ruhani: you're the one who…
slide 3  [black card]  two weeks later
slide 4  [chat]        Ruhani: you awake?
```

## Rendering spec

All values in points (the 393×852 canvas), tuned visually against real
screenshots during implementation.

- Canvas: white `#FFFFFF`.
- Header, 44 pt tall, pinned at top: back chevron at left (≈16 pt inset), then a
  horizontally centered group — 28 pt circular avatar + name in 15–17 pt
  semibold. Hairline separator `#E5E5EA` at the bottom. No status bar.
- Incoming bubble: `#E9E9EB`, black text. Outgoing: `#0B84FF`, white text.
- Bubbles: 17 pt text, ~22 pt line-height, 18 pt corner radius, iMessage-style
  tail, max width ≈ 255 pt, padding ≈ 12×7 pt, 16 pt side inset.
- Spacing: 2 pt between bubbles from the same sender, 8 pt between different
  senders. Sender label (group mode): 11 pt `#8E8E93` above the first incoming
  bubble of a run.
- Typing: incoming-style bubble with three gray dots, ~40×32 pt.
- Timestamp divider: 11 pt `#8E8E93`, centered, 16 pt vertical margin.
- Receipt: 11 pt `#8E8E93`, right-aligned under the last outgoing bubble, 4 pt
  gap.
- Title card: `#000000` background, white centered text, ~34 pt semibold,
  line-height 1.2, max width 300 pt.
- Avatars without an image: deterministic pastel circle from the name hash with
  the initial in white. Group header stacks up to three circles.

## App UI

- Top bar: app name, Open, Save, Download all.
- Left: script editor (monospace textarea) with line numbers and a parse-error
  strip underneath.
- Right: vertical slide rail — every slide in order, rendered at 40% scale,
  labeled with number and kind (`1 · title`, `2 · chat`). Click opens a full-size
  overlay with "Download PNG".
- Live re-render ~200 ms after typing stops. On parse error, show the error and
  keep the last good render.
- First run loads a short sample story. The current script autosaves to
  localStorage. Open reads a `.txt` file; Save overwrites the opened file via
  the File System Access API (Chrome/Edge) and falls back to downloading a new
  copy elsewhere.
- Download all: renders each slide at 3×, packs `slide-01.png` … `slide-NN.png`
  into a zip, with progress feedback.

## Architecture

```
index.html
src/main.js       app wiring: editor, preview, autosave, files
src/parser.js     script text → AST + errors
src/layout.js     measurement + pagination
src/render.js     AST → slide DOM
src/export.js     PNG + ZIP
src/styles.css
src/sample.js
tests/parser.test.js
tests/layout.test.js
```

AST:

```
{
  title, avatar,
  scenes: [
    { card: string | null, items: Item[] }
  ],
  errors: [{ line, message }]
}

Item =
  | { type: 'message', from, out, text, showName }
  | { type: 'time', text }
  | { type: 'typing' }
  | { type: 'receipt', text: 'Delivered' | 'Read' }
  | { type: 'break' }
```

- `parser.js` is pure: text → AST, with line-numbered errors.
- `layout.js` exposes a pure `pack(itemHeights, capacity)` used by the DOM
  measurement pass; measurement itself needs the browser.
- `render.js` builds each slide as a 393×852 node; previews scale a wrapper with
  CSS `transform` so the exported node stays untouched.
- `export.js` runs `html-to-image` with `pixelRatio: 3` on the 393×852 node to
  get 1179×2556.

## Decisions recorded

- Build approach A (client-side app).
- Custom plain-text format; no JSON or form builder.
- No tapbacks, no status bar, no home bar.
- Scene gaps are separate black title-card slides (not in-chat dividers only).
- Frame: iPhone 15/16 — 393×852 pt, 1179×2556 px.
- Each scene begins on a new slide; long scenes paginate automatically.
- iOS-realistic extras in v1: timestamps, typing indicator, Delivered/Read
  receipts, group sender labels, avatars.
- Avatars are data URIs embedded by the UI; no remote URLs.
- Primary browser is Chrome/Edge; Save overwrites via File System Access where
  available, otherwise downloads.
- Dialogue before the first `---` is an implicit first scene with no card.
- Group mode, sender labels, and header avatars are computed per scene.

## Testing

- TDD for `parser.js` and the pure `pack` function (Vitest): happy path, group
  mode, scene/card handling, receipts, forced breaks, pagination edges, errors,
  implicit first scene, per-scene group mode.
- Browser smoke test: sample script renders the expected number of slides.
- Manual visual QA in Chrome against real iMessage screenshots: bubble shape,
  type ramp, spacing, header, card.
- Export check: a downloaded PNG is exactly 1179×2556, including with a data-URI
  avatar.

## Success criteria

- Pasting a multi-scene script renders the right slide sequence with correct
  cast, layout, and cards.
- Downloaded PNGs are 1179×2556 and read as real screenshots.
- Long scenes paginate without splitting a bubble.
- Group chats show sender labels; 1:1 chats do not.
- Parse errors identify the failing line.

## Left to the builder

- Exact CSS geometry for tails, header, and avatar styling.
- Avatar fallback palette and initials typography.
- Keyboard shortcuts and small editor niceties.
- Export filenames beyond `slide-NN.png` (e.g. optional scene slugs).
