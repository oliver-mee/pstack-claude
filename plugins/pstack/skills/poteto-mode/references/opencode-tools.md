# OpenCode mapping

OpenCode 2 loads the native pstack plugin, which registers each skill as `pstack-<name>`. Invoke `pstack:how` as `pstack-how` with the `skill` tool, and resolve relative references from the skill's base directory. Map `Read` to `read`, `Bash` to `shell`, and the `Skill` tool to `skill`.

## Tool actions

| pstack / Claude action | OpenCode equivalent |
| --- | --- |
| Subagent (`Agent` / `Task`) | `subagent` with `agent`, `description`, and `prompt`. It always runs in the background. Omit `sessionID` for a fresh child; pass the returned `sessionID` only to continue that child. |
| Stop a subagent (`TaskStop`) | `cancel` with `ids` in sessions that expose it. See [Agent lifecycle](#agent-lifecycle) for confirmation and what to do without it. |
| Move a child to its worktree | Use `opencode_session_move` with `sessionID` and `directory` if tools are listed directly, or use `tools.opencode.session.move` in Code Mode. See [Writer location](#writer-location). |
| Questions (`AskUserQuestion`) | `question` if the client can display it. |
| Tasks (`TaskCreate` / `TaskUpdate` / `TodoWrite`) | `todowrite` with the complete list when enabled, otherwise a local checklist. |

## Agent lifecycle

- Map a Claude `subagent_type` to a configured OpenCode agent ID. Use bundled IDs as written, such as `pstack:poteto-agent` or `pstack:comment-sicko`; do not assume `general-purpose` exists. Keep the absolute paths to the worker kickoff and skill files in the brief. Omit Claude's `run_in_background` argument: OpenCode always runs subagents in the background.
- Track each returned child ID and its assigned worktree. A `<background-result kind="subagent">` means a child went idle; its descendants or background jobs can still be running. Wait for the result by ending the turn or doing independent work, rather than polling.
- In OpenCode 2.4.5, `cancel` is available with `experimental.full_codemode` when permitted. Pass IDs of your own direct children. `Cancelled <id>.` confirms the native stop joined that child's work and descendants. It does not close the session permanently; do not send another prompt to a stopped writer. The other replies (already finished or no running work found) are not positive stop receipts. Confirm idle and no remaining background work across the subtree separately if they occur.
- Before replacing an abandoned writer or committing, merging, or deploying under a playbook's stop gate, inventory every writer of the worktree, including descendants and workers launched by other sessions. On the same OpenCode server, match the recorded writer IDs and locations against the session list (`GET /api/session`, with `parentID` to walk descendants), active sessions (`GET /api/session/active`), and running jobs (`GET /api/experimental/job`, with `sessionID`, `descendants=true`, and `status=running`). These are server/client APIs, not model tools; a single-session interrupt or wait does not stop or join the tree. Have the owning session or operator stop and confirm any writer you cannot stop yourself. If you cannot establish the inventory or confirm the stops, stop at that gate and report what is unconfirmed.

## Writer location

- For Claude's `isolation: "worktree"`, create a separate worktree at the required base. `subagent` starts a fresh child at the parent's location and takes no worktree or directory argument. A worktree path in the brief does not change where relative tool calls run.
- If a writer needs a different worktree, first launch a fresh child with a bootstrap brief that only acknowledges readiness (no writes, commands or children). After it goes idle, move that child by ID, never the parent. Resume the same child for a read-only preflight: check its actual working directory and Git HEAD against the assigned worktree and pinned base. Send the write brief only after those match. If the native move or the preflight is unavailable, leave the writer lane blocked; pointing a few calls at the worktree does not establish the child's location.

## Read-only review

- There is no `readonly` argument. When the workflow calls for read-only review, choose an independent subagent with a deny-by-default permission profile that allows only the needed reads (for example, read, grep, and glob). Check the effective session rules as well: inherited rules can override the agent's rules. Do not grant shell, Code Mode, writes, or mutating integrations to that reviewer. A role name or instruction in the prompt is not a permission boundary. If no such reviewer is available, report that the read-only lane could not run and leave any gate requiring it blocked.

## Other runtime translations

- The `loop` skill's wake-up mechanism is runtime-specific. Schedule only when the user authorizes a schedule, and do not silently substitute a recurring schedule for a single wake-up. Where OpenCode offers `schedule_create`, use it under that rule, but nothing shows that its run returns to the session, so with that tool alone count the session as unable to wake itself. OpenCode 2.4.4 has no `schedule_create`. Its experimental `automation_create` takes a one-off `at` trigger, such as "in 20 minutes", or a recurring one, and sends its prompt to the session that created it unless told otherwise. Its tool group's description says to use these tools "when the user asks you to schedule, remind, repeat or check back on something, instead of waiting, sleeping or polling". OpenCode offers the automation tools only in a local session. Count a local session as able to wake itself while the OpenCode server runs and automations are on.
- `plugin-dev:skill-development` is a Claude plugin skill, not an OpenCode built-in. Use it only if available. Likewise, `.claude/skills/` and `CLAUDE.md` are Claude-specific paths, not proof that OpenCode loaded an instruction or skill.
- `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects/` holds Claude transcripts, not this OpenCode session's history. Use an available OpenCode history source or say the history is unavailable.

## Per-skill notes

| Skill | On OpenCode 2 |
| --- | --- |
| `setup-pstack` | Use the configured models listed by OpenCode and the model names guidance below. |
| `why` | Use connected sources where available and report missing evidence instead of assuming it. |
| `reflect` | The transcript finder reads Claude Code's folder, so it finds nothing here. From the session's directory, run `opencode session list --format json`, which lists that project's sessions newest first, and pick this conversation by its `title`; another open session can be newer. Run `opencode session export <id> > <file>` and read the file. The export holds every message, compacted turns included. Redirect it to a file, because a pipe can cut it short. Add `--sanitize` to redact sensitive transcript and file data. If the export fails, work from the conversation in your context and say the transcript was not found. |

## Model names

Claude Code model aliases are not OpenCode model IDs. Select a configured chat model only when the user explicitly asks for a model or variant; otherwise let the subagent inherit its model. OpenCode accepts `providerID/modelID` or `providerID/modelID#variant` in the `subagent` tool's `model` field. Look up the ID and variant with `tools.opencode.models` in Code Mode or `opencode_models` when tools are listed directly; do not guess.

- The model sheet is `${XDG_CONFIG_HOME:-~/.config}/opencode/pstack-models.md`. Add that path to the OpenCode configuration's `instructions` array to load role choices; the plugin reads the `session hook` setting directly.
- For role-model skills (`arena`, `interrogate`, `no-comments`, `poteto-mode`, `swarm`, `thermos`), treat a saved user choice as an explicit instruction only when it identifies a configured model. The `subagent` input has no separate effort field; use a listed `#variant` when requested. Omit `model` for `inherit-parent` or `auto`.
- For diverse-model panels, use different available providers only when the user requests those models. Otherwise inherit and state that model diversity was not established.

Use the `models` command to inspect configured models before writing the sheet.
