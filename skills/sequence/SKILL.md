---
name: sequence
description: Control and automate the Sequence macOS video editing app via the `sq` CLI and its local MCP server (`sq mcp serve`) for project inspection, transcript editing, silence and filler removal, clips, markers, exports, and background jobs.
---

# Sequence

Use this skill when the user asks to inspect, edit, transcribe, organize, or export projects in the **Sequence** macOS app using either the `sq` CLI or the local `sequence` MCP server (`sq mcp serve`).

## Setup and Health Check

Confirm the CLI and running Sequence app broker are healthy before running app-backed mutations:

```bash
sq --version
sq app doctor --json
```

If the CLI is not connected yet, connect it to the running app:

```bash
sq app connect
```

To check for or install CLI updates (without touching the Sequence app):

```bash
sq upgrade --check --json
sq upgrade
```

## Core Rules

1. **Read before mutating.** Inspect the current project tree, transcript, clips, markers, and visuals before proposing or applying edits.
2. **Respect the domain model.** Roots are media containers and are never edited directly. Editorial operations target variants and programmes; pass `--agent-session` on CLI writes (or let Agent Mode route edits) to work safely in an agent edit variant without modifying the user's primary cut. Through MCP, call `sequence_begin_edit` with the resolved root or variant ID as `projectId`; it returns the `variantId` and `editSessionId` that every write targets.
3. **Treat IDs as opaque and pass revisions.** Never synthesize or rewrite UUIDs. When a read returns a revision token, pass it on subsequent conditional edits so concurrent user edits are detected rather than overwritten.
4. **Use the narrowest action and respect confirmation gates.**
   - Prefer typed MCP tools when connected via `sq mcp serve`.
   - Never pass CLI `--confirm` flags through MCP; destructive confirmation belongs to explicit direct `sq` CLI invocations or in-app user confirmation.
   - Use `--idempotency-key KEY` when retrying app writes so retries replay rather than duplicate mutations.
5. **Local commands never touch the library.** `sq info`, `sq hash`, `sq transcribe`, `sq models list`, and `sq actions` operate locally; `sq app ...` and `sq run ...` talk to the running Sequence app broker.
6. **Use `sq` and MCP exclusively for edits.** Never write side scripts, invoke external `ffmpeg`, or mutate project files outside Sequence to bypass the engine. Every editorial change must go through `sq` or MCP so undo history, projection, and Sequence Packages stay consistent.
7. **Stop and report unsupported requests.** If Sequence cannot do what the user asked, stop before improvising workarounds and report: (a) what was asked, (b) what is unsupported, and (c) the closest working result Sequence can produce.

## Plan Before Editing

Before touching cuts, pin down the editorial brief:
- **Goal and audience**: What is the core message or story?
- **Platform and format**: Where will it be published (YouTube, Shorts/Reels, podcast, internal demo)?
- **Target length**: Desired runtime (check against spoken duration vs. edited duration).
- **Tone and pacing**: Conversational, tight and punchy, documentary, or tutorial.

## Edit Slop to Avoid

- **Over-aggressive cuts**: Stripping every natural breath or reaction until the speaker sounds robotic.
- **Mechanical pacing**: Uniform silence trimming with no room for emphasis, punchlines, or topic transitions.
- **Dangling half-words or fragments**: Cutting mid-syllable or leaving isolated 1-word slivers between disabled ranges.
- **Blind transcript-only cuts**: Removing or reordering lines without checking framing, slides, overlays, or speaker turns visually.
- **Unverified runtime**: Handing back a cut without checking actual edited duration against the brief.

## Common Workflows

### Discover projects and variants

```bash
sq app projects list --tree --json
sq app projects find "Interview" --json
sq app projects get <project-id> --json
```

### Discover all typed actions and input schemas

```bash
sq actions list --json
sq actions describe <action-id> --json
sq run <action-id> --input-json '<json>' --json
```

### Markers

```bash
sq app markers list <project-id> --json
sq app markers add <project-id> 42.5 --name "Intro hook" --confirm --json
sq app markers add <project-id> --sentence <sentence-id> --name "Key quote" --confirm --json
```

### Exports

Supported targets: `video`, `audio`, `final-cut-pro`, `resolve`, `package`, `frame`, `assets`, `txt`, `csv`, `sbv`, `srt`, `ass`, `vtt`.

```bash
sq app export <project-id> --to srt --output /path/to/captions.srt --confirm --json
sq app export <project-id> --to final-cut-pro --output /path/to/edit.fcpxmld --confirm --json
sq app export <project-id> --to video --container mp4 --output /path/to/export.mp4 --confirm --json
```

### Background jobs and audio sync

```bash
sq app jobs --help
sq app jobs start-audio-sync <project-id> --json
```

### Verify Edits Before Handoff

Always run a verification pass before opening the variant for the user or exporting:

```bash
sq app projection inspect <variant-id> --summary --json
sq app lint <variant-id> --fail-on warning --json
sq app contact-sheet <variant-id> --json
```

- **`projection inspect --summary`**: Confirm `editedDurationSeconds`, `spokenDurationSeconds`, and `unspokenGapDurationSeconds` match the target length and pacing.
- **`sq app lint` (or MCP `sequence_lint_edit`)**: Catch sliver clips, dangling half-words, micro-gaps/abrupt joins, disabled-range overlaps, offline media, or zero-duration edits without rendering.
- **Contact sheets and frame grabs**: Visually confirm framing, titles, overlays, and cut boundaries.

### Inspect visuals before and after edits

Review framing, titles, overlays, layouts, slides, screen recordings, and cuts alongside the transcript:

```bash
sq app inspect <variant-id> --json
sq app inspect <variant-id> --range 60..180 --detail scene --frames 8 --limit 20 --json
sq app frame grab <project-id> --at <seconds|sentence-id> --json
sq app contact-sheet <project-id> --json
```

`sq app inspect` returns a compact header, a deterministic storyboard (accessible temp JPEG paths unless `--output-dir` is set), timed visual-change/speaker-turn/silence/marker cues, and transcript sentence excerpts. Follow `nextCursor` (and pass `--cursor`) to page long projects without unbounded output. Pass `--range START..END` in edited seconds to focus; audio-only variants return a clear error. OCR is not yet available, so `ocrAvailable` is false and `onScreenText` is empty.

Through MCP, prefer the typed `sequence_inspect_video`, `sequence_grab_frame`, and `sequence_contact_sheet` tools. They return JSON metadata plus preview images inline when each is at most 4 MiB and within the result's total inline image budget; if an image is too large, over budget, or unreadable, open the reported `path` and heed the warning. `sequence_inspect_video` accepts `startSeconds`/`endSeconds`, `detail`, `frameCount`, `limit`, and `cursor`, and returns the storyboard images as inline content blocks alongside the structured JSON. Inspect the transcript and visuals before writing, and verify the edited result visually afterward.

### Local media inspection and standalone transcription

```bash
sq info /path/to/clip.mov --json
sq hash /path/to/clip.mov --json
sq models list --json
sq transcribe /path/to/clip.mov --srt --json
```

### MCP server mode

Most MCP clients (ChatGPT, Claude Desktop, Cursor, Claude Code, Antigravity) can be configured directly from **Sequence > Settings > Automation**, or manually with:

```json
{
  "mcpServers": {
    "sequence": {
      "command": "sq",
      "args": ["mcp", "serve"]
    }
  }
}
```

## Installing This Skill

Install with the Agent Skills CLI:

```bash
npx skills add rockstarsunlimited/sequencetool@sequence
```
