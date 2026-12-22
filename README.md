# mh-harness

A Claude Code plugin: an adapted core subset of [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (poteto), MIT licensed (see `LICENSE.pstack`). Imported from pstack 0.15.30; the first commit is the unmodified upstream copy, so `git diff <first-commit> -- skills agents` shows every adaptation.

## Usage

Longer walkthrough with prompts per stage (understand, design, build, ship, overnight): [`docs/GUIDE.md`](docs/GUIDE.md).

Every skill is `disable-model-invocation: true`: Claude never picks one on its own. You type it, or `poteto-mode` routes to it by reading its `SKILL.md`. Skills are namespaced: `/mh-harness:<skill>`.

### Default: start with poteto-mode

    /mh-harness:poteto-mode <goal>. Done when <pass/fail condition>. Evidence: <what proves it>. Constraints: <limits>.

poteto-mode picks a playbook, copies its steps into a todo list (skipped steps stay, marked `skip: <reason>`), routes to the skills it needs, delegates code to `poteto-agent` subagents, and labels each claim measured, inferred, or guessed before reporting done.

Prompting rules (from pstack):

- Give the goal, a falsifiable done condition, the evidence you want, clues, and constraints.
- Leave out the how-to and your guess at the cause.
- Don't write a skill order ("first /how, then /architect"). Name a skill only to override a default.
- It proceeds on reversible work without asking. It always stops for force-push to shared branches, deploys, data deletion, and outward-facing messages.
- "Don't stop" / "going to bed" / "run until done" switches to full autonomy.

Examples:

    /mh-harness:poteto-mode Fix: /api/orders returns 500 when cart is empty. Done when a request with an empty cart returns 400 with a validation message and a regression test covers it.
    /mh-harness:poteto-mode Add CSV export to the reports page. Done when the button downloads a file matching the table's filtered rows. Don't add dependencies.
    /mh-harness:poteto-mode Babysit PR 142 to merge-ready.
    /mh-harness:poteto-mode Migrate every caller of legacyFetch to apiClient and delete legacyFetch. I'm going to bed; run until done.

### Playbooks poteto-mode routes to

| Say something like | Playbook |
|---|---|
| "how does X work", "why is Y like this", "should we do A or B" | Investigation (read-only) |
| a bug report | Bug fix |
| "this is slow" | Perf issue, or Hillclimb for sustained metric work |
| "add / change feature X" | Feature |
| rename, extract, dedupe, move | Refactoring |
| "prototype", "mock it up", "try both" | Prototype |
| "babysit", "get it green", "check on PR X" | Babysit |
| "land / ship the stack" | Shipping |
| "run until done", "/loop until X" | Autonomous run |
| "autopilot this queue" (independent PRs, merge authority granted) | Autopilot-full |
| "build the stack, I'll land it" | Autopilot-stack |
| "own this whole migration/project" (multi-day, many PRs) | Orchestrate |
| "pick up where that session left off" | Session pickup |
| "pause", going offline | Pause safely |
| "clean up worktrees", "free up space" | Worktree and cache cleanup |
| large migration or no playbook fits | figure-it-out skill |

### Skills to call directly

| Skill | Use it when |
|---|---|
| `how` | You want a walkthrough of how code works, or where a change belongs. |
| `why` | You want the design rationale or history, with evidence cited. |
| `teach` | You want to actually understand a change or subsystem; runs `how` + `why` and explains plainly. |
| `recall` | Rebuild your recent context on a topic from past transcripts plus git/gh and the shared record. |
| `in-your-own-words` | Have it restate your goal and problem before any work. |
| `reframe` | Learn the expert words for what you're building, then get your description rewritten with them. |
| `sharpen` | Rewrite a prompt to be deeper, not bigger, before you send it. Does not do the task. |
| `tdd` | Failing test first, when the bug has a cheap local test path. |
| `create-verification-skill` | Generate `.claude/skills/verify-<app>/` so agents can launch, drive, and prove your app's behavior. |
| `maintain-verification-skill` | Audit that verify skill and its feature map against the current app. |
| `reflect` | After a session that taught you something: three reviewers propose skill edits; you approve each. |
| `architect` | Settle types, signatures, and module shape before implementing. Add "with checkpoint" to stop before code. |
| `arena` | Compare N competing designs or implementations, pick a base, graft the best parts. |
| `swarm` | Fan out parallel workers for coverage (test matrix, many files, races). |
| `interrogate` | Adversaries try to break a diff or design; only findings proven by a run survive. |
| `blast-radius` | What could this small diff break outside itself? |
| `correct` | Agents keep making the same mistake here; make it impossible (lint, types, tests). |
| `no-prose` | Audit agent instructions: turn enforceable rules into checks, test whether the rest earns its place. |
| `no-comments` | Strip narration comments from a diff before review. |
| `benchmark-checklist` | Before you trust or report a perf number. |
| `show-me-your-work` | Keep a TSV decision log for long or unattended runs. |
| `figure-it-out` | Design a bespoke auditable procedure for work no playbook fits. |
| `unslop` | Remove AI tells from prose. |
| `technical-writing` | Docs, RFCs, READMEs, PR descriptions, commit messages. |
| `typescript-best-practices` | Reading or editing `.ts` / `.tsx`. |
| `sync-pstack` | See what upstream pstack changed since the last review and pick what to adapt. |
| `ketchup` | Catch me up on what changed since my last message. |
| `bro` | Restate the last reply in plain words. |
| `principle-<name>` | Steer with one named rule, e.g. `/mh-harness:principle-laziness-protocol`. Full list: `ls skills \| grep principle-`. |

### Changing the harness

Edit, commit, push. `plugin.json` has no `version` on purpose: each commit counts as a new version, so there is nothing to bump. Machines with auto-update on pick it up in a later session; to pull it now:

    claude plugin marketplace update mh-local && claude plugin update mh-harness@mh-local

To bring in upstream pstack changes, run `/mh-harness:sync-pstack`. The last upstream commit reviewed is in `skills/sync-pstack/reviewed-commit`.

## What changed from upstream

- Cursor `Task` tool → Claude Code Agent tool. `readonly` roles use `subagent_type: "Explore"`; code-writing parallel workers use `isolation: "worktree"`.
- Grok/Opus slugs and `setup-pstack` model rules → one Claude-only table in poteto-mode's Subagents section (`sonnet` code, `opus` judgment and prose, `haiku` mechanical). Cross-family panels become mixed opus/sonnet seats with fresh contexts.
- `cursor-team-kit` skills → local equivalents: `/deslop` → `/simplify`, `control-ui`/`control-cli` → project verification skill, Playwright, or `/run`. `create-skill` → `writing-for-agents`.
- Transcript paths → `~/.claude/projects/<workspace-slug>/`.
- Cursor cloud agents → local background subagents with `isolation: "worktree"`, or cloud sessions (`claude --cloud`) for work that must outlive the session (Orchestrate, Autopilot). Orchestrate's store lives at `~/.claude/projects/<workspace-slug>/orchestrate/<project>/` (`ORCH_STORE`).
- Worktree cleanup targets Linux/WSL: iOS simulator and Cursor cache steps → bun/npm/pnpm/uv/Docker caches; `worktree-audit.sh` scans Claude Code transcripts. It needs `jq` on PATH for the PR column.
- `ketchup` and `bro` imported (Autopilot replies use ketchup); `/visualize` → Mermaid charts.
- Added in 0.3.0 from upstream 0.15.32: recall, teach, sharpen, in-your-own-words, tdd, reflect, create-verification-skill, maintain-verification-skill. Transcript paths → `~/.claude/projects/<slug>/<session-id>.jsonl`; `.cursor/skills` → `.claude/skills`; reflect's Grok tooling seat → `sonnet`, `create-skill` → `writing-for-agents`, and edits to harness skills go to this repo instead of a `~/.cursor/skills` copy; teach's image generation → ASCII sketches or screenshots.
- poteto-mode re-reads its active playbook after a context compaction. Claude Code re-attaches invoked skills on compaction (checked in a compacted transcript: the `invoked_skills` attachment carried poteto-mode's full SKILL.md) but not the playbook file the agent read.
- Synced selectively with upstream 0.15.51. Taken: shorter principles, unslop, technical-writing, how, architect and interrogate; the eval controls; `worker.md`, goal restating and Autopilot's blocking rule; script fixes; new `reframe` and `no-prose`. `architect` keeps its opt-in checkpoint. Kept ours on purpose: the Claude model table, `why`, `reflect`, and the babysit, opening-a-pr, multi-phase-plan, autopilot-stack and orchestrate playbooks.
- Not imported: setup-pstack, automate-me, poteto-help, make-bot-ui, statechart, ketchup-video, formal-verification skills. `sync-pstack` skips these too.

## Install

On each machine:

    claude plugin marketplace add minosx31/mh-harness
    claude plugin install mh-all@mh-local

`mh-all` contains nothing itself; its dependencies (`bundle/.claude-plugin/plugin.json`) install this harness and every third-party source listed in `.claude-plugin/marketplace.json`.

Then turn on auto-update, which is off by default for third-party marketplaces: `/plugin` → Marketplaces → `mh-local`, or in `~/.claude/settings.json`:

    "extraKnownMarketplaces": {
      "mh-local": {
        "source": { "source": "github", "repo": "minosx31/mh-harness" },
        "autoUpdate": true
      }
    }

## Adding skills

- **Your own:** create `skills/<name>/SKILL.md`. It becomes `/mh-harness:<name>`.
- **Someone else's repo:** add an entry to `.claude-plugin/marketplace.json` and its name to `dependencies` in `bundle/.claude-plugin/plugin.json`. For a repo that keeps its skills in `skills/`:

      {
        "name": "vercel",
        "description": "Selected vercel-labs/agent-skills",
        "source": { "source": "git-subdir", "url": "https://github.com/vercel-labs/agent-skills.git", "path": "skills" },
        "skills": ["./react-best-practices", "./web-design-guidelines"]
      }

  `"path": "skills"` skips the repo's own `plugin.json`, so updates follow its commits rather than its version number. Add `"sha": "<40-char commit>"` to `source` to freeze a source you don't want updating itself.
- **A plugin from the official marketplace:** add `{ "name": "<plugin>", "marketplace": "claude-plugins-official" }` to `dependencies`.

Then commit and push.
