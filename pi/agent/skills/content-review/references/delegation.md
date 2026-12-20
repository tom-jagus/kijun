# Independent content-review exchanges

This guidance is for the main agent coordinating a requested independent content
review. The reviewer reports findings and does not coordinate other agents.

## Select the integration

Use `pi-subagents` with the Kijun `content-reviewer` definition when that
extension is available. See [Workflow dependencies](../../../../../docs/dependencies.md)
for installation, resource filters, activation checks, and rollback. A tool named
`subagent` is not by itself proof that it comes from `pi-subagents`. Confirm the
integration and its supported interface before using the calls below.

Other integrations, including Omarchy's subagent implementation where
installed, may have different agent selection, extension loading, and tool
restriction behavior. Do not assume they enforce the Kijun reviewer contract or
use the `pi-subagents` calls with them. If the selected reviewer identity and
read-only capabilities cannot be verified for the current project and runtime,
report independent review as unavailable. Offer a same-session assessment as an
alternative, but do not present it as independent or install another extension
without authorization.

Tool restrictions are not an operating-system sandbox. The reviewer definition
requests read-only tools and no ambient extensions; check the effective launch
contract rather than assuming the definition alone enforces it. Report any
conflict instead of weakening restrictions or changing models silently.

## Prepare the review

Load `content-review`. Identify target paths, purpose, audience, draft or delivery
stage, and relevant constraints. Use existing context when sufficient. Do not
require the user to restate it or create work records for an ad hoc review.

If the `pi-subagents` loader `subagents_enable` is available but its `subagent`
tool is not, call the loader first. If the integration is unavailable, report it
rather than silently substituting a same-session review.

Select `content-reviewer` from user scope so a project agent with the same name
cannot silently replace it. Launch an asynchronous review with fresh context to
obtain an addressable run ID and saved session for follow-ups. Use one reviewer
turn at a time:

```js
subagent({
  agent: "content-reviewer",
  task: "Review the specified files for the stated audience and purpose...",
  async: true,
  options: { agentScope: "user", context: "fresh", mission: false }
})
```

Use actual paths and context instead of the placeholder task. Include the intended
use, audience, stage, constraints, and necessary source references. Ask for
material findings with locations, evidence, consequences, and stable identifiers.
Do not send the author's whole conversation, private reasoning, or editing grants.
Omit output, gate, acceptance, sharing, worktree, skill, runner, and model
overrides. The reviewer does not inherit the caller's permissions.

Retain the returned run ID and return control while the reviewer runs. Native
completion notification supplies the result and saved session location. Do not
poll or use `bg_wait` for this notification. Read the completed result before
starting a follow-up.

## Discuss findings within the limit

Count at most three reviewer invocations for the entire user review request,
including the initial invocation, resumed turns, failures, cancellations,
retries, and checks of authorized revisions. This limit is guidance, not a
runtime-enforced counter. Do not reset it after clarification or compaction. If
recovering an interrupted exchange and its count is unknown, ask the user.

Read the findings and relevant evidence. Accept supported findings and challenge
unsupported ones with specific sources. Use another invocation only when it can
resolve a material ambiguity, check an authorized revision, or reconsider a
consequential disagreement. Stop early when another exchange would add nothing.
Agreement is not proof, and disagreement alone is not a reason to use all three
invocations.

Resume an eligible reviewer session when continuing the same review. Recheck
current files where relevant; remembered context does not prove they are
unchanged. Inspect the completed run with `subagent({ action: "status", id: runId })`,
then resume it with:

```js
subagent({
  action: "resume",
  id: runId,
  message: "Reconsider F1 against the following evidence..."
})
```

Use the actual retained ID and question. Supply relevant findings, responses,
and source paths, and ask which findings remain, changed, or were withdrawn and
why. Resume returns a new run ID; retain it and wait for native completion. The
stored reviewer contract is retained; do not add model, runner, or permission
overrides.

Start fresh for a separate review with a different purpose or unrelated target,
or when the user requests an assessment without the previous review discussion.
A clarification or revision check within the same review is not a new review.

If a session cannot be resumed, report the limitation. When allowance remains, a
fresh invocation may continue the review using the prior findings, identifiers,
and relevant context. Label it as a fresh fallback, not a resumed conversation.
It does not reset the invocation count.

Resolve factual misunderstandings without involving the user at every exchange.
Ask the user when resolution requires their scope choices, preferences, authority,
or unavailable information. At the limit, report unresolved disagreements and
their evidence rather than forcing agreement.

## Failures and authority

Treat a failed, interrupted, cancelled, timed-out, empty, or missing-skill result
as incomplete review, never as no material findings. After cancellation, stop and
report the incomplete result. For other failures, report the diagnostic and
invocation count; retry only when a clear same-protocol remedy exists and
allowance remains. Do not silently change execution mode or weaken restrictions.

Review grants no permission to revise files, accept work, update records, or
perform Git actions. Use authorized revisions only within the existing scope and
invocation limit; a request for review alone does not authorize a revision loop.

## Report the conclusion

Summarize the reviewed scope, actual invocation count including failures,
material findings and consequences, and any supported reasons for accepting or
rejecting findings. Report remaining uncertainty, disagreements, and questions for
the user. State whether files changed and under what authority.

State explicitly when there are no material findings or when review is
incomplete. Do not describe the reviewer's assessment or a successful launch as
user acceptance of the work.
