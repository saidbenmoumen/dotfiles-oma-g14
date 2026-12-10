---
name: create-pr
description: Create or update a GitHub pull request with a concise summary and useful evidence. Use when asked to create a PR, prepare a branch for review, or update a PR description. Attach plain before/after screenshots or short videos only for meaningful final UI or UX differences, using GitHub CLI.
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Use this template for writing the PR body. Adapt headings to the repository's PR template and instructions.

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md` when present.

### Summary

Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Concrete evidence that the change works. Show a before and after.

Screenshots are S-tier - when the environment is set up for it and the change is visual.

Execution-based evidence is A-tier. Test results, console output. Show the exact test that now fails and passes, using pseudocode.

**Choose media from the final difference, before starting capture.** Compare the final branch with its target's merge base, including affected consumers of shared code. Being touched by a refactor does not make a screen visually changed.

| Final user-visible difference | Publish |
| --- | --- |
| Layout, styling, text, or a changed visible state | Plain before/after screenshot pair |
| Animation, scrolling, gesture, or interaction that needs motion to explain it | Short before/after video pair |
| No UI/UX difference, including a refactor or an accidental branch regression fixed back to baseline | **UI/UX: No user-visible changes.** No media. |

Local parity tests may need extensive captures. Their existence is not a reason to attach them. Publish unchanged comparisons only when the user explicitly asks for parity illustrations. If capture fails, report the limitation rather than claiming there is no UI change.

For each selected pair, identify the concrete final difference it will show. One pair is enough for a localized change. Add another only for a distinct difference; prioritize mobile for responsive/customer UI, then desktop or tablet where their behavior differs. Use the actual target device for desktop-only or native applications.

Use the project's existing capture tools and fixtures. Capture the actual baseline and final implementation with matching synthetic data, viewport/device, browser/runtime, locale, theme, and clock. Use a separate baseline worktree when needed and start only affected apps. Show plain images, without annotations, highlights, or diff overlays. For videos, enable normal motion and record the same short interaction at its original speed. For new/removed UI, show the predecessor/replacement experience or briefly explain the unavailable side.

Inspect the media before attaching it. Omit visually identical images and recordings with no meaningful behavior difference; encoding, setup delays, and incidental pixels do not count. Refresh captures only when their relevant inputs change. Retain detailed logs locally and clean up only temporary services/worktrees you created.

Keep published Evidence to the selected media, short labels, and one to three concise verification bullets by default. For no UI change, the one-line statement plus relevant checks is enough. Report outcomes and material limitations; omit the debugging history, capture inventory, repeated test counts, and fixed intermediate regressions unless needed to understand a remaining concern. Link detailed results when useful instead of pasting them into the body.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.

## Create or update

1. Read repository instructions, the branch diff, working-tree status, target, and any existing PR. Resolve the destination explicitly, especially for forks. Reuse valid check results for the same inputs; run missing or invalidated repository-required checks. Preserve unrelated user changes.
2. For a requested PR, finalize the intended commit before capture, then apply the Evidence rules above. Use a clean worktree when unrelated edits remain. For a body-only request, return the draft and any local media without committing, pushing, or publishing. Report concrete readiness/capture blockers rather than presenting incomplete work as ready.
3. Compose a brief body using the original format above. Read the remote body before an update; preserve user-authored content and refresh agent-owned facts. Keep verification summaries distinct from media. Remove obsolete agent-owned media when the final difference no longer warrants it.
4. Push the intended branch and use `gh pr create` or `gh pr edit`, reusing the branch's existing PR. Attach media directly to GitHub as below. Read the resulting body back, confirm the intended text and attachments, and return the PR URL. Follow requested required-CI waits without waiting on unrelated informational checks.

### GitHub attachments

Before publication-only capture, confirm the relevant `gh pr create/edit --help` lists `--attach` and the account has attachment access to the destination. If unsupported, keep local evidence and report the prerequisite. Use the authenticated GitHub CLI; media needs no separate hosting service or committed files.

Save the full body and selected media in a local directory outside the repository. Use simple filenames and relative Markdown paths in the body, such as `![Before](./before.png)` and `![After](./after.png)`. Images may share a before/after table. Give videos separate **Before** and **After** labels, each followed by a standalone `![](./before.mp4)` or `![](./after.mp4)` paragraph so GitHub renders players.

```bash
gh pr create --repo OWNER/REPO --base TARGET --head BRANCH \
  --title "Describe the change" --body-file /absolute/output/pr-body.md \
  --attach /absolute/output/before.png --attach /absolute/output/after.png
```

Use `gh pr edit NUMBER --repo OWNER/REPO --body-file ... --attach ...` for updates. Pass each selected file once; `gh` replaces its local reference with the uploaded URL. With no media, omit `--attach`. Reuse valid existing attachment URLs when updating unchanged evidence.

A nonzero exit can still leave a created/updated PR with partial uploads. Inspect the returned URL and current body before retrying; repair that PR with `gh pr edit`, retaining successful URLs and attaching only missing files. Verify that local paths were replaced and labels remain correct; check rendered media when browser access is available. Private attachments can require authentication.
