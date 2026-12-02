---
name: agent-graph
description: 'Use /agent-graph to coordinate agents in herdr, promote or hand off a lead, start workers, or contact another Epic lead. Triggers include 「lead に昇格して」「新しい lead に引き継いで」「作業役を立てて」「別の Epic の lead に連絡して」. Provides naming, handoff, stop monitoring, PR creation, Codex review, and harness launch procedures; excludes review criteria and model rankings.'
metadata:
  agent-tools-agents: 'claude codex pi opencode'
---

# agent-graph

Use multiple AI agents in herdr tabs, with a lead coordinating workers.
Keep only small tools and knowledge about when to use them, so individual parts can be replaced as the tools change. This skill does not maintain:

- Review criteria or model rankings. Use each harness's built-in review support, such as Claude Code's `/code-review` and Codex's `review-agent`.
- Lists of model names or reasoning levels. Look up current values when launching.
- A ledger, persistent graph state, or a graph topology embedded in the tools.

Requirements: run inside herdr (`HERDR_ENV=1`); install `jq`. `start.sh` requires Python 3.11 or newer (standard library only). The watcher requires Bash 4 or newer.

## Graph structure

- **Workspace = Epic; tab = role.** Use one herdr workspace per Epic, including a single Issue or investigation. Give implementation, review, and separate investigations their own tabs.
- **Only two kinds of communication edges:** the workspace lead to its sessions, and lead to lead. Workers communicate through their lead rather than contacting other workers directly.
- Leads send instructions and contact other leads with `herdr agent prompt <name>`. Put long instructions in a file and send its path. Workers write their report file and end the turn; the lead reads it after the watcher sends a notice. See [messaging.md](references/messaging.md).

## Naming

Agent names must be unique throughout herdr: 1–32 characters, starting with a lowercase letter, using only lowercase letters, digits, `-`, and `_`. Names such as `172-lead` or `e172.lead` produce `invalid_agent_name`.

| Role | Agent name | Example |
|---|---|---|
| Active lead | `lead-<number>`, or `lead-<project>` / `lead-<project>-<topic>` | `lead-123`, `lead-demo`, `lead-demo-rec` |
| Previous lead after handoff | `lead-<number>-g<generation>` | `lead-123-g1` |
| Worker | `<role>-<issue-number>` or `<role>-<project><issue-number>` | `impl-456`, `impl-demo42`, `review-demo42` |

- Keep separate workspaces for separate concern leads; each runs one watcher. Issue workers get tabs in their lead's existing workspace. Project-prefixed names avoid cross-repository collisions; leave room for `-next` and `-gN`.
- The watcher treats every agent whose name does not start with `lead-` as a worker, including unnamed agents.
- If an Epic in another repository has the same number and causes `agent_name_taken`, stop and inform the user. See [pitfalls.md](references/pitfalls.md).

## Promote a tab to lead

Use a procedure rather than a script. When asked `/agent-graph lead <number>`, follow these steps whether creating a lead deliberately or promoting a tab that has become the lead during an investigation.

1. Check `herdr agent list` for an existing `lead-<number>`. If one exists, stop and explain the handoff procedure below.
2. Name your pane: `herdr agent rename "$HERDR_PANE_ID" lead-<number>`.
3. Label your tab: `herdr tab rename "$HERDR_TAB_ID" lead`.
4. Start monitoring: `bash <skill-directory>/scripts/watch.sh lead-<number>`.

Only one watcher runs per workspace. Starting another for the same lead returns success without doing anything.

## Hand off to a new lead

Start when the user asks to hand off the lead, or when the watcher's context-usage notice arrives (`[watch] lead context usage reached ...`). **For that notice, do not ask the user first.** Finish the current step (the tool call in progress, or the reply to a worker), and do not start new workers. Then perform steps 1–4 and tell the user that the handoff has started and that the new lead is in the tab `lead`.

1. The old lead writes `~/.local/state/agent-graph/<workspace_id>/handoff-g<generation>.md`, using `$HERDR_WORKSPACE_ID`. Include the Issue, decisions, running workers and their state, unresolved questions, next steps, and applicable rules. **Include the instruction that the new lead must perform promotion steps 3–4: label its tab `lead` and start `watch.sh`.**
2. Start the new lead in a new tab and ask it to read the handoff. Follow [launch.md](references/launch.md), and include promotion steps 3–4 in its initial instructions. **Start it with a temporary name beginning with `lead-`**, such as `herdr agent start lead-<N>-next --kind claude --pane "$PANE" -- ...`. Without that prefix the watcher treats it as a worker and notifies the old lead when it finishes reading the handoff.
3. The old lead renames itself, relabels its tab, and renames the new lead **in one shell invocation, in this order**: `herdr agent rename "$HERDR_PANE_ID" lead-<N>-g<generation> && herdr tab rename "$HERDR_TAB_ID" lead-g<generation> && herdr agent rename <new-lead-pane> lead-<N>`. Distinct tab labels help the human operator identify the new lead. The order avoids `agent_name_taken` and minimizes the gap when the active name is vacant. The watcher accepts `lead-<N>-next` during this gap. The new lead performs promotion steps 3–4.
4. Once the new lead has read the handoff, labeled its tab, and confirmed its watcher, **the new lead closes the old lead's tab.** Before closing, read the old lead's pane and confirm it is idle with no background work (no `shell`, `monitor`, or `background task` in its footer) and is not waiting on a confirmation screen; if it cannot be confirmed, leave the tab and check again later. Do not leave old generations open: the handoff document and the session transcript keep what a later lead needs.

Where the understando `teams` plugin is installed, hand off with `understando teams handoff` instead of steps 1–4: it writes the facts of the handoff document, confirms the new lead's receipt, and closes the old lead's tab under the same checks.

Workers continue writing to their assigned report paths after handoff. The watcher resolves the lead by name on each round, so it need not be stopped.

## After compaction

In Claude Code, the plugin's `SessionStart` hook (matcher `compact`, `hooks/after-compact.sh`) runs after every manual or automatic compaction. When your pane is a lead (agent name starts with `lead-`), it adds a notice to your context with the paths of `~/.local/state/agent-graph/<workspace_id>/handoff-g*.md` that exist and the session transcript path. When you receive that notice, read the handoff documents and search the transcript before asking the user to repeat anything that may already have been decided; ask only about what neither settles. The hook prints nothing for workers, outside herdr, or when `herdr` or `jq` is missing, so sessions that are not leads do nothing. Codex and Pi do not install it.

## Tools

| Tool | Usage | Behavior |
|---|---|---|
| `scripts/start.sh` | `start.sh --workspace <id> --cwd <path> --name <name> --kind <kind> --brief <path> --report <path> --receipt <path> --run-id <id> [--pane <id>] [--timeout <ms>] [--ready-grace <seconds>] [-- <native-args...>]` | Creates one worker tab and confirms a matching run ID and brief SHA-256 receipt. On startup failure, inspects the same pane and repairs an unnamed matching agent. `--ready-grace` (default 15 seconds) rereads an unrecognized idle screen before giving up, before the brief is sent. Never automatically answers confirmations or repeats an ambiguous start/prompt. `--pane` resumes only the same recorded run. See [start.md](references/start.md). |
| `scripts/prepare-issue.sh` | `prepare-issue.sh --project <checkout> --workspace <id> --issue <number>` | Reads project and approved machine settings, prepares or reuses a worktree, runs project-owned preparation, and writes a brief. It never launches a worker. The [take-issue skill](../take-issue/SKILL.md) connects preparation and startup. |
| `scripts/watch.sh` | `watch.sh [--ready\|--ensure] <lead-agent-name>` | Polls workers in the workspace every 30 seconds. Wakes the lead and notifies the user when a worker is `blocked` or stops in `done` / `idle`. With `AGENT_GRAPH_LEAD_HANDOFF_PCT` set, it also reads the lead's context usage from the harness session record (Claude Code and Codex only) and sends the lead one handoff request per session ID when usage reaches that percentage; the notice is batched with worker notices and deferred like them. Without the variable it does nothing extra and reads no record. Holds only notification sequences, previous-round observations, process-exit notices, and notification retry counts. A `blocked` worker with confirmation markers triggers a human notice immediately; other stops trigger one after delivery to the lead or two consecutive observations. Failed human notices retry while the stop persists, giving up after three failures. Suppresses workers waiting for background shells (`· N shell` in the footer) and transient `blocked` states without confirmation markers. Also detects exited agents whose panes remain. Defers lead delivery during `working` / `blocked` or a detected Claude Code question screen, without marking the notice as sent. Re-reads the lead by name immediately before sending; failed reads also defer delivery. Replaces a watcher for a different lead in the same workspace. Exits when the workspace closes or the lead disappears. PID, log, and first-observation readiness files live in `~/.local/state/agent-graph/<workspace_id>/`. `--ready` only checks the live watcher; it never starts or replaces one. `--ensure` starts or reuses this lead's watcher and refuses to replace a live watcher belonging to another lead. |
| `scripts/merge-issue.sh` | `merge-issue.sh --project <checkout> --issue <number> --operation merge --requested-issue <number> [--check]` | On an explicit human request only, checks this operator's linked PR, current-head administrator approval, and required CI. The calling skill interprets the request in the operator's language and binds its Issue number. Preview is read-only; the write rechecks gates and pins the head SHA. See [merge.md](../take-issue/references/merge.md). |
| `scripts/pr.sh` | `pr.sh --title <title> --body-file <absolute-path> [--gh-user <account>] [--reviewer <account>] [--base main] [--draft]` | Requires a clean worktree, pushes, creates a ready PR, and prints its URL. Resolves authentication once and pins the token for gh operations and HTTPS GitHub pushes. Without `--gh-user`, uses the environment token's owner or gh's active account. Optional `--reviewer` requests the configured reviewer on a new or reused PR. Reuses an existing open PR for the branch and base, promoting a draft to ready unless `--draft` is requested. |
| `scripts/review.sh` | `review.sh [--uncommitted] [--base <branch>] [--out <file>]` | Runs `codex exec review` against the merge-base with `origin/<base>` (default `main`) and prints the output file path. |

- Watcher notices include the agent name, pane ID, tab label, status, classification (permission request / awaiting confirmation / stopped), and the last eight pane lines. They say "stopped" rather than "completed", because the worker may be waiting after a rejected confirmation. Read the report file when present; otherwise inspect the pane.
- See [herdr.md](references/herdr.md) for answering confirmations. The lead must inspect merges and force pushes before answering; do not approve them automatically.
- **Lead question-screen protection applies only to Claude Code.** The watcher does not detect Pi lead question screens. Do not assume equivalent protection in other harnesses.

## References

| File | Contents |
|---|---|
| [start.md](references/start.md) | Receipt-based worker launch, result JSON, and safe resumption |
| [launch.md](references/launch.md) | Launch arguments for Claude Code, Codex, agy, and Pi; how to look up models and reasoning levels |
| [herdr.md](references/herdr.md) | Tabs, agent operations, confirmations, and status semantics |
| [messaging.md](references/messaging.md) | Instructions, reports, and communication with other Epic leads |
| [pr-review.md](references/pr-review.md) | Implementation → tests → review → PR; focused reviews |
| [pitfalls.md](references/pitfalls.md) | Operational pitfalls and limitations |
| [promotion.md](references/promotion.md) | Rules for adding and retiring tools |
