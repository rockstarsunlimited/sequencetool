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

1. **Read before mutating.** Inspect the current project tree, transcript, clips, or markers before proposing or applying edits.
2. **Respect the domain model.** Roots are media containers and are never edited directly. Editorial operations target variants and programmes; pass `--agent-session` on CLI writes (or let Agent Mode route edits) to work safely in an agent edit variant without modifying the user's primary cut.
3. **Treat IDs as opaque and pass revisions.** Never synthesize or rewrite UUIDs. When a read returns a revision token, pass it on subsequent conditional edits so concurrent user edits are detected rather than overwritten.
4. **Use the narrowest action and respect confirmation gates.**
   - Prefer typed MCP tools when connected via `sq mcp serve`.
   - Never pass CLI `--confirm` flags through MCP; destructive confirmation belongs to explicit direct `sq` CLI invocations or in-app user confirmation.
   - Use `--idempotency-key KEY` when retrying app writes so retries replay rather than duplicate mutations.
5. **Local commands never touch the library.** `sq info`, `sq hash`, `sq transcribe`, `sq models list`, and `sq actions` operate locally; `sq app ...` and `sq run ...` talk to the running Sequence app broker.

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
