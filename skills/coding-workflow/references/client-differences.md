# Client differences

The workflow, its approval gates, and its order are the same in Codex and Claude. Only the client controls differ. Rely on the tools and mode actually available in the current session; this table does not prove that a tool exists.

| Concern | Codex | Claude |
| --- | --- | --- |
| Native Plan mode | Codex Plan mode | Claude Code plan mode |
| Submit a plan for approval | The client's plan approval control | `ExitPlanMode` |
| Structured questions | `request_user_input`, or `request_user_input_async` within its rules | `AskUserQuestion` |
| Global instructions | `~/.codex/AGENTS.md` | `~/.claude/CLAUDE.md` |
| Project-local Spec Kit | `.agents/skills/speckit-*` | `.claude/skills/speckit-*` |
| Fallback branch prefix | `codex/` | `claude/` |

## Claude

- **Plan mode:** without usable Spec Kit, plan in Claude Code plan mode. If `EnterPlanMode` is available, use it to request the switch; otherwise ask the user to switch. Submit the plan with `ExitPlanMode` and wait for approval before mutations. Plan approval does not cover later gates.
- **No plan mode:** in Claude clients without one, such as a regular claude.ai chat, present the complete plan in chat and wait for explicit written approval. Never claim that Plan mode ran.
- **Questions:** a dismissed or declined `AskUserQuestion` is not approval, and neither is an answer submitted automatically by a configured timeout. If the tool is unavailable, use the chat fallback in [native interactive decisions](interactive-decisions.md).
- **No repository access:** without a checkout or the required Git and hosting tools, deliver the plan, review, or proposed changes in chat. State which workflow steps could not run instead of inventing commits, issues, or PRs.
- **Permission prompts:** allowing a tool call permits that call only. It does not answer an issue, implementation, or merge gate.
