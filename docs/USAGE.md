# Usage — dsh-side-chat

This is the semantic reference for `@flyer103/dsh-side-chat`: what a side chat inherits,
what it isolates, what it may change, and what closing it destroys. The core panel was
verified against DSH `0.2.2-rc.3`; the current Desktop build `0.4.0-rc.1` covers host
plugin loading, route mounting and side-session creation (see
[Compatibility](#compatibility) for what each claim covers); see
[DESIGN.md](DESIGN.md) for rationale and [CONTRACT.md](CONTRACT.md) for the host/client wire
contract.

English | [中文](../README.zh.md)

## Requirements

| item | value |
|---|---|
| DSH | core panel verified on `0.2.2-rc.3`; host plugin loading, route mounting and side-session creation covered on the current Desktop build `0.4.0-rc.1` (see Compatibility); the host half is a plain ESM Cordis plugin |
| UI surface | Web GUI only (`dsh.client.platform: web`), as a native tab in the right Sidebar; includes the Desktop app window |
| Node.js | `>= 22` for the repository and its tests; the plugin has no runtime dependencies |
| profile | a normal DSH profile such as `desktop` or `web` |
| services | `webServer` and `agents` are required; `std:timer` (DSH 0.4+) or the legacy `timer` service is used when present; `sessionData`, `sessionPersistence`, `attachments`, `fileReferences`, `sessionReferenceResolver` are used when present |
| UI language | follows the DSH language setting: `zh` and `en` are built in; other languages fall back to English |

The plugin imports nothing from `@deepseek-ai/*`, so there is no build step and no version
coupling beyond the DSH APIs above.

## Install

A side chat is a profile plugin. `dsh plugin --profile <name> add <spec>` installs the
package and appends it to the profile's `dsh.profile.bundles`; the profile's own
`cordis.patch.yml` is not edited and **no patch row should be added by hand**. The plugin's
`cordis.patch.yml` is the bundle patch, applied automatically once the package is listed as
a bundle. Installation is version-gated only by what the package declares: this package
declares no `engines.dsh` and no DSH peer, so DSH does not block it.

Pick the profile you actually run: `desktop` for the Desktop application, or `web` (or
another profile you created) for a `dsh web` process. A profile is modified only when it is
the one named here.

### From npm

```bash
dsh plugin --profile desktop add @flyer103/dsh-side-chat
dsh plugin --profile desktop add @flyer103/dsh-side-chat@0.13.2   # pin a release; x-release-please-version
```

The recommended path. The published package carries both halves as plain files, so there is
no `prepare` script and no package-build approval; without a version suffix `add` installs
the `latest` tag. Pin a version when you need reproducibility.

### From a local checkout

```bash
cd /path/to/dsh-side-chat
dsh plugin --profile desktop add "$(pwd)"
```

pnpm records a `link:` dependency, so the profile keeps loading this checkout. Re-running
the command is safe; it reports `Already installed` instead of adding a duplicate.

### From GitHub

```bash
dsh plugin --profile desktop add github:flyer103/dsh-side-chat
```

This installs from the repository instead of the registry — use it for an unreleased commit
or when the registry is unreachable; the same package is published on npm (see above). It
needs the repository to be reachable with `git`. There is no build step and no `prepare`
script, so no package build approval is needed. Pin a commit or a released tag when you need
reproducibility: `github:flyer103/dsh-side-chat#<commit>` (or `#v0.13.2`). <!-- x-release-please-version -->

### From a tarball

```bash
cd /path/to/dsh-side-chat
npm pack                       # writes flyer103-dsh-side-chat-0.13.2.tgz; x-release-please-version
dsh plugin --profile desktop add "$(pwd)/flyer103-dsh-side-chat-0.13.2.tgz"  # x-release-please-version
```

An `https:` tarball URL is accepted the same way.

### With the bundled installer (local checkout only)

```bash
node scripts/install.mjs --profile desktop            # install
node scripts/install.mjs --profile desktop --dry-run  # show the plan, change nothing
node scripts/install.mjs --profile desktop --uninstall
```

The script wraps the same `dsh plugin` commands, verifies that
`dsh --profile <name> --dump-config` composes the `dsh-side-chat` row, never restarts
DSH, and never edits the profile's `cordis.patch.yml`. The `desktop` profile is the
exception: the launcher refuses to dump it (see [Verify and restart](#verify-and-restart)),
so the script reports that it could not verify the composed row and leaves the check to you.

### Desktop profile note

Quit the Desktop app before running a `dsh plugin --profile desktop` command, then reopen
it afterwards. The app owns its profile's package operations, and a change made while it
is running is only guaranteed to load after a restart. The `desktop` profile must have
been initialized once by opening the app.

### Verify and restart

For a profile you boot yourself (`web`, or a profile of your own), ask the launcher to
compose it and look for the inserted row:

```bash
dsh --profile web --dump-config | grep -A2 '== @flyer103/dsh-side-chat'
```

You should see the inserted row:

```yaml
- id: dsh-side-chat
  name: '@flyer103/dsh-side-chat'
```

The `desktop` profile cannot be dumped from the CLI: the launcher answers `error: profile
"desktop" is managed exclusively by the Electron application` for any boot command, with or
without the app running. Check it in the Desktop app's Plugins page instead, or read the
profile manifest — the dependency and the bundle row must both name the package:

```bash
grep -n 'dsh-side-chat' ~/.dsh/profiles/desktop/package.json
```

```text
"@flyer103/dsh-side-chat": "link:/path/to/dsh-side-chat",   // dependencies
"@flyer103/dsh-side-chat",                                  // dsh.profile.bundles
```

Restart DSH (quit and reopen the Desktop app, or restart the `dsh web` process). The
「侧边会话」 card appears on the right Sidebar's guide page in the next session you open.

## First use

1. Open any session. In the session header, click **「Open sidebar」** (「打开侧边栏」) to
   expand the right sidebar.
2. The sidebar's guide page lists the **「Side chat」/「侧边会话」** card. Click it; the side
   chat opens as a native tab in that column. If the sidebar already shows other tabs, use
   the tab strip's add control to open the guide page. No agent or fork work happens yet;
   there is no session-header side-chat button and no floating overlay, and every click on
   the guide card opens a new tab rather than focusing an existing one.
3. Send the first message. That send creates that tab's side session: it forks the parent's
   context, injects the boundary message, and starts the agent.
4. Open another side chat whenever you need one: click the guide card again, or press the
   **New side chat** (「新建侧边会话」) button in any side-chat tab's status bar. Each
   additional tab is an independent side session, created on its first message, and its chip
   is numbered within the parent session (**Side chat 2** / 「侧边会话 2」, …).
5. Keep talking, stop a running turn, or close one tab. Collapsing the sidebar or switching
   to another tab only pauses that tab's live updates and keeps its side session; closing a
   tab destroys only that side chat, and the other side chats and the main session keep
   running.

A side chat is created lazily. Opening and closing a tab without sending a message produces
no session, no model request, and no cost — opening any number of tabs costs nothing until
each one sends.

## Turn process

Each settled turn shows one process row above its answer, shaped like the main
transcript's: a muted chevron row that reads **Completed**, **Completed in 4m 33s**,
**Failed** or **Stopped**, and folds that turn's reasoning blocks and tool calls. It is
collapsed by default; without reasoning or tool calls the row is inert. Expanding shows the
turn's reasoning folds and compact tool cards: the tool name plus its command/path gist, the
failure badge, and a **Show output** disclosure with the result (not a raw arguments dump).
The assistant's
answer itself stays outside the fold, so the transcript reads: user message → process row →
answer. While a turn is still streaming, the live attempt renders inline as before; the
process row replaces it when the turn settles.

## Question dialogs from the side chat

While the main agent is asking a structured question (`ask_user_question`), each open side
chat of that session shows the same question in a small card above its transcript: the
question text, its detail, and the option labels. **Discuss in side chat** copies that text
into the side-chat composer, so you can reason about the choice with the side agent before
answering. The card is observe-only: the main conversation still owns the dialog and the
answer, and nothing in the side chat can answer, dismiss or delay it. The card follows the
latest request for that parent session and disappears when you dismiss it or answer in the
main conversation (the next request replaces it).

## Restore after restart

Host-held side sessions are lost from memory when DSH restarts, but their session logs are
not: reopen a side-chat tab and it reattaches to the side session it had before the reload
through this browser's tab mapping; when that mapping is gone, the empty tab lists the saved
side chats of **that main conversation** above the empty state (attributed through the
side-chat boundary prompt, or the session header when present), and one pick cold-resumes
the session. A page reload that drops the tabs does not hide the live sessions: they stay in
the same list until the Host restarts, then they become ordinary cold restores. Choosing one
cold-resumes that agent from its session log (the stored agent preset and the side developer
section are recomposed on resume), then the tab continues the same conversation; closing the
tab still deletes it. DSH restores the dock tab itself, but this plugin's in-memory panel is
not part of that layout, which is why a restored tab reattaches (or shows the list) when it
mounts.

## Inheritance semantics

### Completed-turn seed

The side session is seeded with the parent session's event prefix through its last
completed turn (`turn/end`). A turn still in flight is not part of the seed because an
unclosed turn cannot be forked.

The create response reports `inheritedEventCount`: the number of parent events copied into
the seed. That number is also the tab's floor: the host never re-sends events below it, so
the tab shows only the conversation that happens after the boundary. A parent with no
completed turn yet produces an unseeded side session (floor `0`).

Each side chat takes its own seed when its own tab creates it, so two side chats opened at
different times can start from different parent states.

### In-flight context snapshot

Everything the parent committed after that boundary — user messages, assistant text, tool
calls, failed tool results — is read from the parent's live log and appended as reference
text inside the injected boundary message. This is what lets a side chat know what the
main session is doing *right now*, not just what it finished.

The snapshot filters system noise (runtime-context blocks, `<system-reminder>` payloads,
plugin-injected messages and other non-user sources) so the side agent sees the
conversation rather than harness plumbing. It is capped; when the parent did a lot after
the boundary, the most recent activity is kept and older items are marked as omitted. Like
the seed, this snapshot is per side chat: it is read when that tab's side session is
created.

### Inherited runtime

The side session runs a composed copy of the parent's agent preset
(`agentPresets.composeFrom`), so it gets the same tools, skills, prompt sections and
permission rows. It also inherits:

- working directory (`cwd`)
- provider / model / max output tokens
- sandbox mode
- approval policy

### Not inherited

- The main session's transcript is never written to. Side-chat turns do not appear in the
  main conversation.
- The side session is not listed in the session list or workspace.
- Later main-session messages are not pushed into an existing side chat. The snapshot is
  taken at creation; a side chat does not follow the main session afterwards.
- Side-chat content is never merged back into the main transcript.
- Sub-agents are off-limits: the boundary and developer instructions tell the side agent
  not to interact with existing or new sub-agents, even if the parent used them.

## Isolation semantics

- The side agent is created with `origin: 'subagent'`, which keeps it out of the session
  list. It deliberately has no `parentSession`, so it does not appear in the subagent
  catalog either.
- One side session per side-chat tab. A parent session can hold several side-chat tabs in
  the same pane; each tab owns its own side session, persisted log, live stream and
  status/draft state. Closing a tab ends only that side session — it cannot be reopened —
  and the other side chats and the parent session are unaffected.
- The side session owns its own persisted log on disk. The main session's log is untouched.
- Host handles live in memory. A GUI or host restart loses every live handle; the persisted
  logs survive, so a reopened or restored tab can cold-resume them (see Restore after
  restart). A page reload drops the client tab state; the tab mapping reattaches the previous
  side session, and a rebuilt tab that reuses its per-tab identity while the host is still
  running also reattaches through `create` (idempotent per identity).
- The tab does not attach to the session through the generic client `sessions` service: a
  parentless subagent-origin session is not addressable there. Its message sources are the
  host's live `/side-chat/api/events` stream and the read-only
  `/side-chat/api/snapshot` polling route; both answer only for sessions this plugin
  created and return `not-found` for anything else — the tab cannot read other sessions.

## Mutation semantics — the point of this plugin

Unlike read-only side-chat plugins, this one is expected to change files:

- Tool calls run with the same tool chain and the same working directory as the parent, so
  `write`, `edit`, `bash` and other enabled tools act on the **same files**.
- A file edited from a side chat is really edited. The main session sees the change on its
  next read; nothing is sandboxed away or simulated.
- The boundary instructions tell the side agent that forked history is *reference only*:
  do not continue the parent's task, but do perform real, minimal edits when the user asks
  for them, and report what changed.
- Side-chat changes are never mirrored into the main transcript, so the main session is not
  told about them by the plugin. Say what you changed, or let the main session discover it.
- Git state is a non-goal: the plugin does not branch, commit, push, or revert on your
  behalf. Commands you ask for are ordinary tool calls in the workspace.
- Concurrency: a side chat and its parent — and several side chats of the same parent — can
  act at the same time, and there is no extra file lock between them. Avoid editing the same
  file from more than one of them at once.

## Sidebar tab behavior

- The side chat is a native tab type of the right sidebar (`kind: side-chat`, registered
  with `multiple: true`), so one parent session can open several side-chat tabs in the same
  pane; every tab body fills that column. The first side chat of a parent session is
  labelled **Side chat** (「侧边会话」 when DSH is in Chinese); later ones append their
  ordinal — **Side chat 2**, **Side chat 3** (「侧边会话 2」, 「侧边会话 3」). There is no
  floating window, no fixed width, no shadow or mask, and no page overlay.
- The tab body has a status bar (status dot plus the localized status — Not created yet /
  Running… / Sending… / Idle, or 尚未创建 / 运行中 / 发送中 / 空闲 — and the localized queue
  count while messages queue, plus the **New side chat** / 「新建侧边会话」 button that
  opens another side-chat tab in the same pane), the message list, the composer, and — once
  the side chat has usage data — the usage dock under the composer.
- Messages: user bubbles with timestamps; assistant Markdown streamed token by token while
  the turn runs (reasoning folded, tool calls folded with their arguments and results); a
  `Working…` row naming the tool a running turn waits on and its elapsed time; the
  running/thinking indicator only when neither live text nor in-flight work is visible yet;
  optimistic pending messages;
  error banner. Markdown uses the shell's renderer (GFM tables, code fences with localized
  copy/wrap controls, footnotes) and only falls back to a reduced built-in renderer when the
  shell does not export `MarkdownText`; the fallback covers headings, lists, fences,
  quotes and simple tables only, with raw HTML shown as literal text. LaTeX reaches KaTeX
  through the shell grammar — `$…$`, `$$…$$`, `\(…\)` and a `\[…\]` that starts a line — and
  a settled reply additionally gets a column-0 bare display environment
  (e.g. `\begin{align}…\end{align}`) wrapped as `$$\n…\n$$` by the plugin, since that
  spelling never enters math on its own; streaming text, code fences, existing math and an
  indented or unclosed environment stay literal, as does a `\[…\]` that does not start a
  line. Hovering a table reveals a **复制表格** / **Copy table** chip that puts the rendered
  grid on the clipboard both as an HTML table and as tab-separated text: a rich-text
  target — Feishu docs, Word, a browser editor — pastes it as a real table, and a
  spreadsheet pastes it as cells; the fallback renderer's code fences get the same copy
  chip.
- Composer: `Enter` sends, `Shift+Enter` inserts a newline. The send button becomes
  **Stop** while a turn is running and the composer is empty; typing a draft turns it back
  into Send, and the message queues behind the running turn.
- The draft box grows with what you type — up to the main composer's 14 lines, and never
  more than half the panel's height — then scrolls inside that box; sending or clearing the
  draft shrinks it back to one line.
- The message list follows the newest message while you stay at the bottom; scrolling up
  stops the auto-follow.
- Several side chats can run at once: the guide card opens a new tab on every click, and
  each tab's status-bar new-side-chat button does the same. Each additional tab starts empty
  and creates its own side session on its first message.
- Each side-chat tab keeps its own side session, transcript, scroll position and draft. The
  tab type sets `keepMounted`, so switching tabs, switching sessions, collapsing the column
  or changing dock mode preserves every tab's state.
- Collapsing the sidebar or switching to another tab makes that tab invisible: its live
  updates pause and its agent and transcript are kept. Closing one tab is the destructive
  action for that side chat only (see lifecycle).

### How messages reach the tab

While the tab is visible it keeps one live connection open: `POST
/side-chat/api/events`, an SSE stream carrying an opening baseline (fork floor, committed
events, current status and the in-flight assistant attempt), every newly committed session
event, agent status/error notifications, and a `live` replacement for the attempt that is
currently being generated. The tab renders that attempt — reasoning, tool-call arguments
and Markdown text — as it arrives, so a reply types itself into the panel; when the
attempt settles, the committed `assistant/message` replaces the live row. The host clears
the live attempt on commit (and says so on the stream), so the streaming row and the
committed row never both render. When several side chats are open, each visible tab keeps
its own connection for its own side session; they do not share one.

A hidden tab aborts the stream — its right sidebar is collapsed, it is not the active tab,
or the browser tab is hidden — and reconnects with a fresh baseline when it becomes
visible again. The baseline includes the in-flight attempt, so text produced while the tab
was hidden is recovered.

If the transport cannot stream — no readable response body, a JSON refusal, or a response
that buffers and delivers no opening frame within about 2.5 s (for example a proxied or
bridged page) — that tab permanently falls back to `/side-chat/api/snapshot` polling:
roughly every 0.4 s while the side agent runs and every 1.5 s when idle. The snapshot also
carries the in-flight attempt, so fallback tabs still see text grow, at poll granularity;
the running indicator and the optimistic pending bubble cover the rest. A tab never runs
both paths at once, and a stream that drops after its baseline reconnects with backoff. The
same committed entries also feed the bottom usage dock; there is no separate statistics
request, route or timer.

### Usage dock

Under the composer card the panel shows a slim metrics row with this side chat's total
tokens, cache-hit percentage, and a small context-occupancy ring with its percentage — the
same relationship to the composer as DSH's own composer dock. It appears once the side chat
has its first usage sample; before that (and before any side session exists) the row is
absent, and the context ring appears only after a context window is known. The row resets
when a new side session is created and stays fixed for the life of the current one.

Hovering the readings exposes the exact numbers: the token tooltip lists the exact bucket
counts behind the total (uncached input, cache read and output, plus a cache-write segment
when the provider reports cache-write tokens), and the context tooltip shows the approximate
`~used / window` pair. Totals and the cache-hit denominator always include cache-write
tokens. There are no click-open dialogs; turns, steps and tokens per second are not shown in
this version.

The counters are side-scoped: they are folded from the committed events the tab already
receives above the fork floor — this side chat's own requests, including the inherited
context its first request re-sends — so they never include the parent's earlier requests, and
they update as each step settles. `assistant/message` and `assistant/attempt` settlements
supply the usage, with the settlement's stream usage chunk as fallback; a retried step
replaces its earlier sample instead of double-counting (`llm/retry-started` closes the slot).
The cache-hit percentage is the cache-read share of billed input tokens (uncached input +
cache read + cache write).

Context occupancy is deliberately different: it is absolute and approximate. The side chat's
prompt really carries the inherited context, so the percentage is the provider-reported
prompt size of the newest sample — including that inherited part — divided by the route's
context window. The host supplies that denominator on the snapshot and stream `hello`
payloads (as an optional field) because a seeded side session usually never appends its own
`request/context` event; if the side chat later appends one (for example after a model
switch), that window takes precedence. The number deliberately omits DSH's projected-token
correction for content added since the sample, so it can trail the main composer's meter by
up to one step. Treat it as an early-warning signal, not an exact reading.

The dock follows the DSH language setting like the rest of the panel. Its content is fixed:
it does not follow the Performance & usage detailed/compact preference, and there is no
setting to hide it.

## References (`@`)

The composer searches the same two domains as the main composer — workspace paths and
sessions — and sends the same prompt spellings (a session mention is assembled when the
message is sent). The plugin itself reads no file content and no session log; a picked
reference is text, and any content comes from DSH's own services.

### Files and folders

The pick inserts a plain `@path` mention; DSH's file-reference guidance (installed on every
agent that can call `read`) tells the model to read the referenced file, so the pick itself
reads nothing and sends no content.

- Type `@` at the start of the message or after a space to open the menu for this side
  chat's working directory (inherited from the parent). Keep typing to narrow it. `@"` starts
  a quoted path for names with spaces; picking a directory inserts its trailing slash and
  keeps the menu open inside that directory.
- The inserted spelling matches the main composer: `@path`, `@"path with spaces"`, `@dir/`,
  or an open `@"dir/` while descending into a quoted directory. Committed user bubbles show
  such references as chips.
- Before the first message the tab has no side session yet, so the menu lists the parent
  session's working directory; once the side session exists it uses the side session's own
  agent. Either way discovery is bounded by the same workspace and returns names only.

### Sessions

The menu also lists other sessions (titles, and their workspace only when it differs from
this side chat's). Picking one references it the way the main composer does: the draft shows a
readable `@[title]`, sending expands it to the canonical `@[title](dsh-session:…)` mention,
and DSH's session-reference service prepares a read-only snapshot of that session as context
for this side conversation's next request. This is the same service the main session uses, so
the budget, truncation and "untrusted reference" rules are DSH's, not this plugin's.

- Sessions are searched only for an unquoted `@`; `@"…` searches paths only, like the main
  composer. Discovery matches session title, id and working directory — never transcript text.
- The side-chat menu lists sessions from the same workspace first. The addressed agent itself
  is never offered: before the first message that is the parent session, after it that is the
  side session. The parent's history is already inherited through the fork seed.
- The readable `@[title]` token is editable text: if you change or delete it before sending,
  that reference is dropped (and the literal text is sent) rather than pointing at a wrong
  session. Duplicate picks of the same session expand one occurrence each.
- A profile whose DSH build does not mount `sessionReferenceResolver` simply lists files only.
- A session-reference preparation failure happens after the prompt is accepted and terminates
  that side turn, exactly as it does in the main session; the tab then shows the turn error
  through its normal error/status path.

### Keyboard and failure behavior

- Keyboard: Up/Down move through the rows (wrapping), Enter or Tab inserts the highlighted
  row, Escape closes, and moving focus out of the composer closes it. Mouse picking works too
  and keeps textarea focus. While the menu has a candidate, Enter picks instead of sending;
  when there is nothing to pick (still loading or no match), Enter closes the menu and sends
  the draft.
- With neither reference provider available the menu never opens and Enter simply sends; an
  `unavailable` answer is remembered for that tab, so a transient failure hides the menu until
  the tab is reopened.
- Session chips in committed user bubbles are presentation only: no click, no navigation.
- `/` commands, skills and generic (non-image) file attachments are not part of the side-chat
  composer.

## Images in the composer

The composer accepts images the same way the main composer does, and stores them through
DSH's own attachment pipeline — the plugin never reads or interprets image bytes itself.

- **Three inputs**: paste an image (a screenshot, or an image copied from the file manager),
  drop image files onto the composer card, or press the paperclip button and pick one or more
  images. Accepted types are the deployment's image media types (PNG, JPEG, WebP and GIF with
  the shipped attachment provider). A dropped or pasted non-image file is ignored (no message,
  no upload); dropping it still never navigates the page away.
- **Upload immediately**: each image starts uploading as soon as it is added. The rail above
  the textarea shows a local preview plus `uploading`, `ready` or `error`; a rejected file
  shows the localized reason and can be retried or removed. Uploads never block typing, the
  `@` menu, IME composition or `Enter`.
- **Deployment limits apply**: per-image source bytes, pixel and dimension limits, images per
  message, and the aggregate bytes per message are the mounted attachment provider's policy,
  not this plugin's. The composer accepts the same images the main composer would; the reason
  code comes back when something is refused.
- **Send**: `Enter` sends the text plus every `ready` image, in the order they were added. A
  message may contain only images — no text is required. Images that are still uploading or
  failed are not sent; they stay in the rail so you can retry or remove them after the send.
  A rejected send keeps the draft and returns the sent images to the rail.
- **Vision models only**: if the side session's current route does not accept image input
  (the model reports no `image` modality), the send is refused with a localized reason before
  anything is appended. Switch the parent/route to a vision model and send again; nothing was
  lost.
- **History**: committed user bubbles render the images as thumbnails; clicking one opens the
  full image. A stored object that has been deleted or corrupted renders a failed placeholder
  instead of breaking the row. A pending (optimistic) row shows the same thumbnails and is
  retired when the committed message with the same text and image ids arrives.
- **Where the bytes live**: images are stored under the DSH home (`~/.dsh/attachments/v1`
  with the local attachment backend) and served to the tab by the plugin's own read route,
  which re-verifies the object on every read. DSH never deletes attachment objects, so an
  image you remove before sending, or one lost with a closed tab, leaves an unreferenced
  object on disk. It is harmless and not an error; nothing lists it.

Image input needs the shipped attachment bundle (`@deepseek-ai/dsh-attachment-local`), which
the default DSH composition mounts. A profile without it answers `unavailable` for uploads;
text-only sending is unaffected.

## Localization

The tab's user-facing copy follows DSH's language setting (Settings → General → Language /
语言). Chinese and English are built in: choosing 中文 renders the Chinese copy and choosing
English renders English, without a restart. Switching the language re-renders already-open
tabs immediately — the tab chips (including the numbered titles of later side chats), the
sidebar's guide card, the status bar and its new-side-chat button, empty states, composer
placeholders, fold and tool labels, the usage dock's labels and tooltips, and error titles
all follow. The tab title and guide entries are thunks re-read by the sidebar projection, so
they switch in place.

Other active languages (for example one added by an external language pack) fall back
through DSH's locale chain to English, so the tab never shows a raw key or blank copy.

Technical detail stays in English by design: host-returned error messages, routes, event
and tool names, and tool arguments/output are not translated. An error strip shows the
localized title on its first line and the untouched host message on a second monospace
line, which is omitted when it would only repeat the error code.

## Token cost

Each side chat sends its inherited history with its first request, so that request is
roughly as large as the parent's next request. Each side chat then grows on its own — turns
in the main session after creation are not added to it — and its snapshot is taken when
that tab creates it, so side chats opened at different times carry different history.
Treat each side chat's first message as "one extra parent-sized request": with N concurrent
side chats, that inherited-context cost is multiplied by N. The dock under each tab's
composer totals that side chat's own spend as it goes: the inherited prompt its first request
re-sends is part of that total, while the parent's earlier requests are never folded in. Use
its context percentage to watch how full the window is getting, and the main session's own
statistics for the whole-log view.

## Approval behavior

The side session inherits the parent's approval policy. With a `never` policy (for example
the `danger-full-access` preset) tools run without prompts.

With a policy that asks the human, the approval prompt is **not rendered inside the
side-chat tab**, and the side agent waits for an answer that the tab cannot give. Until
approval surfacing ships (P1b), use a profile/preset whose policy does not require
interactive confirmation for side chats that need to write files or run commands.

## Lifecycle and destruction

| action | effect |
|---|---|
| open the guide card / press a tab's new-side-chat button | a new client tab instance only; no agent |
| first send in that tab | create that tab's side session: fork seed, snapshot, boundary message, agent |
| collapse sidebar / switch tab | that tab's live updates pause; its tab state, draft and side session are kept |
| close the tab | client clears that tab's state, then calls `close` if its side session exists; host removes the handle before disposing it |
| close during a running turn | dispose cancels that side session's turn; the handle is gone; other side chats keep running |
| close result | that tab's agent is disposed; the host then deletes that side session's own persisted directory from the Host process with `node:fs/promises.rm` (best effort, guarded to that directory); the other side chats and the main session are unaffected |
| reopen | the closed side session cannot be reopened; opening the guide card or the new-side-chat button starts a new tab, whose side session is created on the next message |

Disposal happens whenever a side session existed; artifact deletion is best effort. If the
persistence service cannot locate the artifact or the removal fails, close still succeeds
and only leaves the side session's own artifact on disk as an orphan — it is never shown in
the GUI or the session list, and the main session and workspace are never affected. Closing
a tab that never sent a message only discards the empty client tab, and closing one
side-chat tab never disposes another tab's side session or touches the parent session. A
racing `close`/`prompt` returns `not-found` rather than double-freeing.

## Compatibility

- Verified target: DSH `0.2.2-rc.3` (Desktop profile, Web GUI). The core panel was verified
  against a real `dsh web` process in an isolated DSH home with a fresh `web` profile: the
  plugin launches, the pre-existing host routes answer (including the SSE route's JSON
  fallback), and the client bundle is served. The stream frame contract is covered by the
  host/client unit tests and an in-process end-to-end check over a real HTTP server. The
  `@` route (file/folder and session candidates) and the image upload/read routes are covered
  by unit tests, with the combined `@` route and the raw image routes additionally framed over
  an in-process real HTTP server; the session mention spelling was checked against the
  installed build's own parser; and the LaTeX display-environment wrap is covered by client
  unit tests plus a real micromark parse of the normalized text. None of these has been
  exercised in a real-process GUI.
- The table copy chip's clipboard payload is covered by client unit tests: both flavours
  (`text/html` table and `text/plain` TSV), the escaping and header handling, and the
  text-only fallback used when the browser rejects the combined item. A manual paste into a
  rich-text target such as Feishu docs or Word has not been recorded.
- The current Desktop build is `0.4.0-rc.1`. Its Agent API separates empty-session
  creation from historical startup: a seeded side session is built with
  `ctx.sessionData.create` and started with `ctx.agents.createFromData`; an unseeded one uses
  `ctx.agents.create`. Older releases without `createFromData` keep the legacy seeded
  `ctx.agents.create` path. Host contract tests cover both paths. DSH `0.4.0-rc.1` exposes
  the timer service as `std:timer` instead of `timer`; the host plugin injects only
  `webServer` and `agents` and looks up either timer name when present, so it mounts on both
  releases. A real `dsh web` process in an isolated DSH home on `0.4.0-rc.1` was checked to
  load the plugin and answer `POST /side-chat/api/list` and `/side-chat/api/status` with JSON.
  The full GUI verification above has not been repeated on `0.4.0-rc.1`.
- Web platform only, and the entry point is the right sidebar's tab system
  (`ctx.sidebarRightTabs`, `ctx.sidebarRight`). There is no CLI/TUI UI for the tab; the host
  routes exist whenever the profile loads the plugin.
- `package.json` declares no `engines.dsh` and no DSH peer dependency, so DSH does not
  version-gate installation. That is not a compatibility promise: only the versions and
  surfaces named here are verified. `dsh.plugin.json` records the original tested DSH
  version as metadata only; DSH does not read that file.
- Node.js `>= 22` for the repository tooling; the plugin code itself is dependency-free
  ESM.
- The host and client halves share no imports, only the routes in
  [CONTRACT.md](CONTRACT.md) — JSON calls plus one SSE event stream.

## Uninstall and rollback

```bash
dsh plugin --profile desktop remove @flyer103/dsh-side-chat
```

or

```bash
node scripts/install.mjs --profile desktop --uninstall
```

Then restart DSH. Rollback has no migration step: the dependency and the bundle row are the
only installed state, and no main-session transcript, schema, or workspace file was
modified by the plugin's installation. Side sessions are ephemeral by design, so there is
no history to migrate. If you installed into a throwaway profile, delete
`~/.dsh/profiles/<name>` after removing the plugin.

## Troubleshooting

**The right sidebar's guide page has no 「侧边会话」 card.**

1. Confirm the bundle is composed. For a profile you boot yourself:
   `dsh --profile <name> --dump-config | grep -A2 dsh-side-chat`. The `desktop` profile
   refuses `--dump-config` (the Electron app owns it), so check the app's Plugins page or
   list the profile's dependencies: `grep -n dsh-side-chat ~/.dsh/profiles/desktop/package.json`
   must show both the dependency and the `dsh.profile.bundles` entry. If nothing shows,
   re-run the install command for the profile you actually run (`desktop` for the Desktop
   app, `web` for a web process).
2. Restart DSH. A change made while the profile was running is not guaranteed to load
   without a restart, and the `web` profile is startup-only.
3. Expand the current session's right sidebar with 「Open sidebar」. If the sidebar already
   shows other tabs, use the tab strip's add control to open the guide page.
4. Check that the client half loaded: the Plugins page (or the plugin inventory) should list
   the `dsh-side-chat` row as active; browser devtools show a client import error if it did
   not.

**The tab opens but the first message fails.**

The tab shows an error banner with the host's error code. `create-failed` means the fork or
agent creation rejected — check the DSH log. `not-found` means the parent session is gone
(closed, or the GUI reloaded): close the tab and open a new side chat. `unknown-source` means
the session the tab was opened for no longer exists.

To check the host half directly, call a route with an empty body; a live plugin answers
`{"ok":true,...}`:

```bash
curl -s -X POST "<dsh-web-base-url>/side-chat/api/list" \
  -H 'Content-Type: application/json' -d '{}'
```

**The side chat seems stuck.**

It may be waiting for an approval its policy requires the human to answer (see the
approval section), or a tool is still running. A running turn shows a `Working…` row with the
tool it is waiting on and the elapsed time, ticking once a second — a long command with a
quiet row is work in progress, not a frozen panel; expand the row to read the tool arguments
and output so far. A turn with no such row and no text yet is still thinking or calling the
model. Press Stop to cancel the turn; a cancelled turn keeps the work it already produced.
Check that the tab is the active tab in an expanded right sidebar; a hidden tab deliberately
stops live updates. If the panel still reports a running turn after the host has finished
one (for example after a laptop sleep dropped the connection), the tab recovers on its own:
a stream that stays silent for 45 s is re-established and one snapshot catch-up reconciles
the state, so a stuck indicator that survives more than about a minute means the turn really
is still running on the host.

**A refresh lost the side chat.**

Tab state lives in memory, but the session log and a per-browser tab mapping survive. A tab
that comes back with the same identity reattaches to its previous side session through that
mapping; if the mapping is missing, an empty tab lists the saved side chats of this main
conversation. While the Host is still running, a rebuilt tab with the same identity also
reattaches through `create` (idempotent per instance key); after a Host restart, pick the
saved conversation from the list or open a side-chat tab again. Closing a tab still destroys
its side session, so a closed chat is not restorable; the list shows only chats whose logs
still exist.

**Clicking the guide card starts another side chat instead of focusing the old one.**

That is intended: one parent session can hold several independent side chats, and the guide
card — like the status bar's new-side-chat button — opens a new one on every activation.
Close the tabs you no longer need; closing one only destroys its own side session.

**A reply appears all at once instead of streaming.**

The tab tries the live event stream first. If the page transport buffers responses, or the
host cannot open the stream, the tab detects the missing opening frame and falls back to
snapshot polling for that tab; replies then arrive at poll granularity or, at worst, when
they commit. Reload the page to retry the stream. If streaming never works, check the
browser devtools network panel: `/side-chat/api/events` should be an open request with
`text/event-stream`, and the host log should show no route registration warning.

**The draft box never grows past one line.**

Since 0.10.2 the composer owns its height by measuring the draft (`fitComposerHeight`)
instead of relying on CSS, so a one-line box with an inner scrollbar means an older client
half is still loaded. Restart DSH, reopen a side-chat tab, and check the installed copy —
`grep '"version"' ~/.dsh/profiles/desktop/node_modules/@flyer103/dsh-side-chat/package.json`
should read `0.10.2` or later (for a `link:` install that file is the checkout itself).
Releases before 0.10.2 capped the box at 150 px where `field-sizing` applied and could not
grow at all where it did not.

**`dsh plugin --profile desktop add ...` fails.**

Quit the Desktop app first, and make sure the `desktop` profile was initialized once by
opening the app. Do not point the installer at `web` while you run the Desktop app unless
that is the profile you mean to modify.

**GitHub or tarball install fails.**

The CLI needs `git` and network access for `github:` specs; `npm pack` output must be
referenced by an absolute path or an `https:` tarball URL. This package has no `prepare`
script, so no package build approval is required; if pnpm asks to allow build scripts, it
is about a dependency, not this plugin.

## Known limitations

- **Approval prompts are not surfaced in the side-chat tab.** See above.
- **A closed tab cannot be restored.** Closing destroys only that side session. A side chat
  that was open when the GUI or host restarted is a different case: its log survives, and the
  tab can reattach or an empty tab can cold-resume it (see Restore after restart). The other
  side chats are unaffected.
- **Every side chat carries its own inherited context.** Its first request is about as large
  as the parent's next request, so N concurrent side chats multiply that cost.
- **Artifact deletion is best effort.** The agent is always disposed, but the side session's
  own session log can be left on disk as an orphan when removal fails. It is never listed in
  the GUI or session list.
- **Token streaming needs a streamable response.** The browser GUI and the Desktop window
  stream normally; if a transport buffers the response (detected by a missing opening frame
  after ~2.5 s), the tab falls back to polling committed events, so replies then appear at
  poll granularity or on commit.
- **History is not refreshed.** The snapshot is taken once per side chat, when that tab
  creates it.
- **`@` completion needs at least one host reference provider.** The shipped web stack mounts
  both the file-reference and session-reference services, so both domains list; a profile
  with only one mounted lists that domain only, and with neither the menu stays hidden and
  `@` text is sent unchanged. An `unavailable` answer is remembered for that tab, so a
  transient failure hides the menu until the tab is reopened.
- **Session references are prepared by DSH, not by this plugin.** The side chat inserts the
  canonical mention and sends it; a build that does not mount the session-reference service
  never lists sessions. A preparation failure terminates the side turn (the prompt was
  already accepted), and the reference snapshot is read-only, budgeted and truncated by DSH
  exactly as in the main session. Session discovery matches title/id/workspace only, and a
  session-reference chip has no click action.
- `/` commands and skills, and generic (non-image) file attachments, are not implemented in
  the side-chat composer.
- **Image input is images-only and needs a vision model.** Dropped or pasted non-image files
  are ignored. A route whose model does not accept images refuses the send with a localized
  reason (the draft and the images stay). Image handling reuses DSH's attachment provider, so
  the deployment's limits and media types decide what is accepted.
- **Removed or unsent images stay on disk.** DSH attachments are never deleted, so removing a
  thumbnail, a failed send, or closing a tab after uploading leaves unreferenced objects under
  the DSH home. They are never referenced by a session and appear in no list.
- **The image rail is per tab and in-memory.** Closing the tab discards it; a host restart
  loses the rail (the side chat itself can be restored from its log, without the rail), and a
  stale reference is refused with the "image is no longer available" reason instead of being
  sent.
- **P1b items are designed but not implemented:** model picker for the side session,
  approval rendering in the tab.
- **The usage dock is approximate and side-scoped.** Token and cache-hit totals cover the
  side chat's own requests — including the inherited context its first request re-sends — and
  never the parent's earlier requests; context occupancy is the newest provider-reported
  prompt size without DSH's projected-token correction, so it can trail the main composer's
  meter by up to one step. The dock shows no turns, steps or tok/s and has no click-open
  dialogs.
- **A reattached tab can undercount earlier usage.** A tab that reattaches to an existing
  side session reloads at most the trailing 2000 entries of the session log, so usage events
  older than that snapshot page are not folded and the dock's totals are low. A tab that has
  watched the side chat since creation is unaffected, because it receives every committed
  event.
- **The dock does not follow Performance & usage.** DSH can render its own composer
  statistics in detailed or compact mode; the side-chat dock has fixed content and ignores
  that preference.
- **The table copy chip belongs to the rendered DOM, not to Markdown text.** It is appended
  by the plugin after the shell renders, so it follows the rendered grid: a wide table that
  scrolls horizontally carries the chip with its content. The clipboard carries the rendered
  cell text in two flavours (an HTML `<table>` plus tab-separated plain text), so bold,
  inline code and link markup are not preserved and a pasted table keeps no cell styling
  beyond header cells; a target that reads only plain text (or a browser that refuses the
  combined write) still gets the tab-separated grid. A message that switches locale re-labels
  an idle chip; a chip that is mid-confirmation keeps its label until the 1.2 s window ends.
- The tab is Web-only, and the plugin is not a replacement for the native conversation UI.

## File map

| file | role |
|---|---|
| `lib/index.js` | host half: `webServer` routes including the SSE stream and the read-only `references` lookup, live assistant-attempt folding, fork seed + recent-context snapshot, boundary injection, per-identity (per-tab) side-session registry, the optional `contextWindow` on snapshot/`hello`, close/dispose |
| `lib/client.js` | client half: right-Sidebar tab type + guide entry, one tab body per tab instance (SSE/poll message sources, streaming rendering, composer, `@` file-reference completion and chips, bottom usage dock, RPC calls), numbered chips + the new-side-chat button, and the close handler |
| `cordis.patch.yml` | bundle patch inserting the `dsh-side-chat` loader row |
| `package.json` | `dsh.bundle.patch`, `dsh.client` (web platform), package identity, `node >= 22` |
| `dsh.plugin.json` | community manifest metadata; DSH itself does not read this file (see the README) |
| `scripts/install.mjs` | idempotent local installer/remover with `--dry-run` |
| `tests/` | `node --test` unit tests for the host and client halves |

## Related documents

- [README](../README.md) — positioning, comparison, quick start.
- [DESIGN.md](DESIGN.md) — scope, phases and adversarial notes.
- [CONTRACT.md](CONTRACT.md) — routes, Sidebar tab integration and rendering contract.
