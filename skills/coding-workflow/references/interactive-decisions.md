# Native interactive decisions

Use the current client's native structured selection UI when it can collect the answer needed by the workflow. Use concise action-specific options in the user's language and retain free-text input when the UI provides it.

## Choose the available control

- The tool names below are examples for each client: `request_user_input` and `request_user_input_async` belong to Codex, `AskUserQuestion` to Claude. Use only tools actually exposed in the current session.
- For a required decision, use a native control that waits for the answer when the current mode and tool rules permit that use. For example, use blocking `request_user_input` for permitted clarification in Plan mode. Follow the actual tool descriptions and mode restrictions, especially for approvals.
- In Claude, use `AskUserQuestion` when it is available. By default it waits for the answer, so it suits clarifications and the approval gates of this workflow. Do not use it to approve a plan in Claude Code plan mode; `ExitPlanMode` presents the plan for approval.
- In Codex, use `request_user_input_async` only when its rules allow the question, useful work independent of the answer can continue, and no unresolved approval would be bypassed. The tool returns immediately, and Codex can remove an unanswered card when the turn ends. When the only remaining step is to get an answer and no permitted blocking control is available, ask directly in the final chat message.
- With usable Spec Kit, planning runs through its installed procedure in a writable mode. Require native Plan mode only on the path without usable Spec Kit, with the exception in [client differences](client-differences.md) for Claude clients that have none. For native plan acceptance, prefer the client's plan approval control when offered. A skill or submitted answer cannot toggle modes; wait for the actual transition before mutations.
- For a chat fallback, put the complete question, all options, and any reviewable context in the final message. Accept a clear written reply. Use ordinary chat text for this fallback.

## Present a concrete decision

- Ask only for missing information or a decision required by the current workflow. Do not add extra approval gates or “test” questions just to show the UI. Keep existing valid approvals instead of asking again because a native form is now available.
- Name the relevant issue, PR/MR, or proposed standards change and include its link or reviewable context in the question. Use two or three mutually exclusive choices when they cover the decision. Offer a real defer/decline choice for an approval.
- With usable Spec Kit, clarify unresolved decisions after `speckit-plan`. Present the plan and offer “Refine plan” or “Generate tasks” when it is ready for task generation. Present the revised plan and repeat the choice after refinement. A submitted “Generate tasks” choice authorizes `speckit-tasks` for that plan.
- Without usable Spec Kit, ask about task generation after presenting the plan: “Generate tasks,” “Revise plan,” or “Stop here.” Approval authorizes task generation, not issue creation or product implementation.
- After presenting tasks with usable Spec Kit, ask whether to create the issue and branch now: “Yes, create issue and branch” or “No, keep plan and tasks.” Without usable Spec Kit, offer “Create issue and commit planning files,” “Revise tasks,” or “Stop here.” Identify the proposed scope and explain that approval covers recording the issue, establishing its branch in the selected checkout, and making a separate planning-only commit. Reuse an already associated issue and any valid approvals; never create a duplicate.
- Resolve a genuinely missing checkout choice before planning-file writes. If a suitable active task worktree was detected, reuse it without another location question. After issue creation and the planning commit, offer “Run speckit-implement” with usable Spec Kit or “Start implementation” otherwise, plus “Keep committed plan only,” identifying the issue, commit, and worktree. A worktree provisioned by Codex or Claude Code settles the location choice, not implementation approval.
- For a feature PR/MR ready for review, offer “Merge after successful CI” and “Leave open.” The question identifies the specific feature PR/MR; all existing CI, review, scope, and release-PR restrictions remain in force. Do not offer skill-managed merging for Version Packages/Changesets release PRs.
- For conflicting coding standards, offer concrete actions such as “Keep existing rule” and “Adopt proposed rule,” stating the actual difference and affected scope. Discovery and audit can continue read-only; the user's choice does not authorize unrelated migrations.
- Keep task-generation approval, issue/branch/planning-commit approval, implementation approval, and merge approval separate. Native plan approval on the non-Spec-Kit path does not replace any later gate. One answer must not silently approve subsequent phases.

## Await the submitted answer

- Only an explicitly submitted option or a clear user-authored answer counts. A tool acknowledgment that the question was displayed, a preselected option, elapsed time, cancellation, an empty result, or a timeout is not approval.
- While an asynchronous question is pending, continue only work independent of the answer. If the turn must end before the answer arrives, put the full unanswered question and options in the final message. If the user reports that the card disappeared, restate the question in chat without reopening the same asynchronous card. Wait for the answer before taking dependent actions.
- Match a delayed answer to its original question and task artifact. Reuse it if still valid; if the proposed action or scope materially changed, explain the change and obtain a new decision.
- A clear written approval remains valid within the host's rules.
