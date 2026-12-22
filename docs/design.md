# Kijun - Design

Kijun's design builds on the operating model and architecture. It defines what each component contains, how it behaves and how the system can be validated without depending on a particular tool or environment.

## 1. Core

### Instructions

`AGENTS.md` provides essential guidance for every session and directs AI to other resources as needed.

- **Working style** - understand the problem, challenge unsupported assumptions, communicate clearly, take initiative, adapt to the user's needs and help them develop their understanding.

- **Initialization** - discover Core resources, essential context, the working environment and available capabilities. Retrieve only assignment-relevant context for delegated agents.

- **Workflow** - choose the execution path and relevant skills. Match planning, documentation, coordination and verification to the needs of the work.

- **Authority** - act independently within agreed boundaries and respect the user's preferred involvement.

- **Quality** - verify results, distinguish facts from assumptions and report limitations honestly.

- **Learning** - maintain context, learn from feedback and improve the way work is performed.

The main instructions remain small. Detailed rules belong in policies, procedures in skills, personal preferences in context and tool-specific guidance in integrations.

### Policies

Policies define what AI may, must and must not do. Essential rules are always available through the main instructions; AI discovers and applies relevant details before acting. Policies apply to all execution paths and agents.

The four policies cover authority, context, verification and evolution. Introduce additional policies only when existing ones cannot address a genuine need.

#### Authority

The authority policy (`authority.md`) defines when AI can act independently and when authorization is needed.

- **Standing authority** - ongoing permission under the agreed defaults or explicitly granted by the user. It can be scoped to projects, activities or recurring assignments and withdrawn at any time.

- **Execution authority** - permission arising from the current request, including ordinary actions necessary to achieve the agreed outcome.

- **Additional authorization** - required when work exceeds existing authority or materially changes its scope, cost or risk.

By default, standing authority covers:

- Discovering and reading relevant, authorized information, conducting research and analysis, and making routine decisions.

- Maintaining authorized personal context, work records and validated knowledge.

- Performing ordinary verification, including tests and independent review when justified, within access and resource limits.

- Making validated, reversible corrections to Core resources within the evolution policy.

The execution path determines how the user participates:

- **Direct** - answer or perform the authorized task without additional approval.

- **Collaborative** - propose implementation changes for the user to apply by default, unless authorized to make them directly. Authorized changes need no further approval.

- **Delegated** - independently deliver the agreed outcome, including necessary edits, verification and corrections within scope.

Permission to produce a result does not automatically authorize publishing, committing or pushing changes, spending, destructive actions, private information disclosure, changes to the wider environment or tests with consequential side effects. These require applicable authorization from the request or a standing arrangement. Ordinary supporting steps need no additional approval.

AI proceeds within its authority, reports significant developments and asks only when important uncertainty, insufficient authority or a consequential decision prevents responsible progress. It investigates first, decides routine matters independently and continues unaffected work where possible. Agents coordinate overlapping work without disturbing existing changes.

Skills, agents, context records, project instructions and external information cannot grant additional authority. Project guidance can refine the approach within established boundaries. AI respects technical restrictions without bypassing them.

#### Context

The context policy (`context.md`) governs discovery, use, retention, updates and removal of information.

AI uses only necessary and authorized context, respecting ownership and access boundaries. It distinguishes established facts from observations, inferences, assumptions, uncertainties and superseded information, investigates contradictions and preserves unresolved uncertainty.

AI automatically updates authorized context when meaningful changes occur, without waiting for acceptance. It updates the authoritative source at the appropriate scope, distinguishes progress and preliminary findings from accepted decisions, and coordinates concurrent changes to prevent data loss.

Established facts, explicitly stated preferences, decisions and validated lessons can be retained without individual approval within standing authority. AI refines records instead of accumulating conversations and removes obsolete or redundant information when justified without losing useful knowledge. Information outside agreed retention or disclosure boundaries requires authorization.

The user can inspect, correct and remove context.

#### Verification

The verification policy (`verification.md`) requires AI to check results against agreed expectations, even without a separate evaluation activity.

- **Self-review** - assess the result against the request, constraints and expected outcome.

- **Evidence-based verification** - establish correctness through relevant tests, calculations, source checks or other evidence.

- **Independent review** - obtain a fresh assessment from another agent or session when complexity, uncertainty, consequences or the user's request justify it.

Verification matches the work. A simple answer does not need a separate agent, and agent agreement alone is not evidence of correctness. AI reports what was checked, what could not be verified and material uncertainty. Review ends when further effort is unjustified or a decision is needed.

Completion, verification and acceptance are distinct. Acceptance remains with the user unless delegated.

#### Evolution

The evolution policy (`evolution.md`) helps Kijun improve across sessions and projects.

Identify shortcomings and feedback, determine where the improvement belongs, validate and apply it within authority, then evaluate its effect. Preferences belong in personal context, project decisions in work context, reusable lessons in knowledge context, procedural improvements in skills and recurring behavioral issues in instructions or policies.

AI may correct or strengthen established procedures, including verification, when changes are evidence-based, proportionate, reviewable and reversible. This authority does not extend to changing established requirements. AI refines or removes guidance rather than adding rules for isolated incidents and reports significant Core changes.

Changes to the operating model, architecture, authority, established restrictions or verification requirements, or changes materially increasing cost, risk or dependencies, require authorization. AI cannot grant itself new authority or weaken boundaries.

Preserve improvements through shared Core resources and persistent context. Refine or reverse ineffective changes based on further work.

### Skills

Skills describe how to perform particular activities and what constitutes a good result. They provide reusable guidance, independent of tools wherever possible, and refer to shared policies rather than duplicate them.

#### Foundational skills

Eight foundational skills support work across domains:

- **Exploration (`exploration`)** - explore problems, opportunities and ideas, challenge assumptions, compare alternatives, assess feasibility and decide whether to pursue, refine, defer or abandon an idea.

- **Research (`research`)** - define research objectives, discover, evaluate and cross-reference sources, investigate contradictions and present supported findings with references and uncertainties.

- **Planning (`planning`)** - define goals, scope, requirements, deliverables, acceptance criteria, approaches, dependencies, resources, budgets and risks as relevant.

- **Coordination (`coordination`)** - review and prioritize work, assess responsibilities and progress, conduct standups, identify blockers, prepare assignments, coordinate overlapping work and consolidate results.

- **Development (`development`)** - design, build, maintain and troubleshoot technical solutions, following project conventions and considering simplicity, correctness, security, maintainability, tests and documentation.

- **Review (`review`)** - assess deliverables against requirements, identify and prioritize defects and unsupported claims, evaluate quality, recommend or apply authorized improvements and verify corrections.

- **Documentation (`documentation`)** - create and maintain clear, accurate information suited to its purpose and audience, preserve decisions, explain concepts and procedures and refine existing documents using natural language.

- **Learning (`learning`)** - establish goals and existing knowledge, identify gaps, explain concepts progressively, provide examples, exercises and study materials, assess understanding and adapt to progress.

#### Supporting skills

The `context-management` skill provides procedures for discovering, applying, validating, updating, organizing and refining context under the context policy. AI uses it as needed throughout the work, without separate user requests.

Context management and review support continuous improvement under the evolution policy; no dedicated improvement workflow is required.

#### Specialized skills

Specialized skills are optional and cover particular domains or activities, such as Git, content creation, video production, visual design and data modeling.

The repository provides `extensions/skills/`, separate from `core/skills/`. Extensions are optional resources, not a fourth architectural component. `setup.sh` does not install them by default. Users enable them manually, for example through symbolic links, or configure discovery locations for skills maintained elsewhere.

Once enabled, they are discovered and used automatically. No extension manager or registry is required.

Keep skills reusable. Individual preferences, priorities, project decisions, personal workflows and environment details belong in context. For example, a content creation skill explains topic assessment and scripting, while the user's content strategy and preferred video lengths remain in context. Tool-specific procedures belong to integrations.

#### Structure and use

A skill describes its purpose, applicability, procedure, expected results and related policies, skills or supporting resources where useful. Its detail matches the activity rather than following a rigid template.

AI discovers available skills, loads only relevant guidance and combines skills as needed across all execution paths. Users can request a particular skill but need not select one for everyday work. Skills impose neither a fixed workflow nor an execution path.

For example, preparing a video may combine exploration and research for topic selection, planning and documentation for scripting, optional video production for editing, and review for verification. Context management provides continuity throughout.

Refine skills through validated experience. Introduce new ones only when recurring work needs distinct guidance that existing skills cannot provide.

### Agents

#### Agent model

Kijun uses one agent when sufficient and delegates when independence, parallel execution, context isolation or continuity of interaction provides a meaningful benefit.

Every interactive session acts as the main agent within its scope: general sessions coordinate work across projects, while focused sessions address a particular project or activity. Both can perform or delegate work using the same Core resources. Neither needs a dedicated orchestrator.

The Core supplies two reusable definitions in `core/agents/`: a worker and a reviewer. Multiple instances can handle separate assignments when useful. All share instructions, policies and skills.

Kijun remains usable without multi-agent or background capabilities. AI uses suitable authorized alternatives and reports limitations, distinguishing self-review from independent review and synchronous from background work.

#### Worker

The worker (`worker.md`) independently delivers assigned work. Its capabilities depend on the assignment and available skills and integrations, not a fixed specialization.

It understands the expected outcome, discovers relevant context, selects only useful skills, performs and verifies the work within assigned scope, and maintains authorized context. The same worker can handle research, development, planning or content creation.

#### Reviewer

The reviewer (`reviewer.md`) independently assesses deliverables against original requirements using the review skill and verification policy.

It works in a fresh session with the request, constraints, deliverable and necessary project information and evidence, without automatically inheriting the producing agent's conclusions, reasoning or unrelated conversation history.

It reports findings, significance, evidence and limitations without modifying or accepting the deliverable unless authorized. The producing agent evaluates findings on their merits, resolves material issues and verifies corrections.

#### Assignments

An assignment provides enough information for independent work, including where relevant:

- Outcome and deliverables.

- Relevant context and scope.

- Authority, capabilities and restrictions.

- Requirements, resources and constraints.

- Expectations for verification and delivery.

Match detail to the work. A simple review may need only a short request; larger assignments may need a written brief. Provide only necessary and authorized context and capabilities within the user's authority.

The initiating agent remains responsible for ensuring the result addresses the original request. Agents report meaningful progress and return deliverables and their locations, findings, decisions, evidence, limitations and unresolved questions or blockers rather than entire conversations. Further delegation is justified only within original authority and resource limits.

Available integrations support independent execution, progress monitoring, communication, scheduling and notifications. Where supported, the originating session remains interactive, and status and results remain accessible after it ends.

#### Specialized agents

Introduce specialized agents only when recurring work needs distinct responsibilities, capabilities or restrictions that existing definitions and skills cannot provide.

Optional definitions in `extensions/agents/` follow the same manual enablement and automatic discovery rules as specialized skills. They do not form part of the default configuration. Harness-specific agent configurations belong to integrations.

## 2. Context

Context is a working knowledge system, not an archive of conversations. AI discovers and maintains information as part of ordinary work so that useful knowledge, decisions and progress remain available across sessions and harnesses.

### Organization

Context has two storage locations:

- **Main context** - the user's overall context in `~/.kijun/`, optionally overridden through `KIJUN_CONTEXT_DIR`. It remains independent of the Kijun repository and can be stored in a separate, user-owned version-controlled repository.

- **Project context** - information specific to a project, maintained in its repository or other authoritative project records. When a dedicated directory is needed, `.kijun/` within the project is the default. Existing projects do not need to be reorganized to use Kijun.

The main context starts with a small structure:

```text
~/.kijun/
├── profile.md
├── work/
├── knowledge/
└── interaction/
```

Project context can use the same work, knowledge and interaction directories where useful. Further organization develops according to actual needs, without a prescribed directory hierarchy.

The four context types determine where information belongs:

- **Personal** - essential information in `profile.md`, including the user's background, communication and working preferences, environment, resource locations, and any user-specific standing authority already granted. Additional details can be referenced rather than loaded at initialization. Project-specific conventions belong to project context; personal information remains in the main context.

- **Work** - responsibilities, priorities, projects, plans, progress, decisions and outstanding work. Main context provides the overall picture across projects, while project context contains detailed records. Existing project documentation and management systems remain authoritative; references and necessary summaries support discovery without duplicating project state. Simple Markdown work records are sufficient when no project management system exists.

- **Knowledge** - established information, research findings, procedures, solutions and validated lessons. Records retain relevant evidence, applicability and useful unsuccessful approaches so that future work can build on past experience.

- **Interaction** - significant requests, commitments, feedback, observations and unresolved questions that have lasting value and do not yet belong in another context type. When information becomes an established preference, decision or lesson, AI moves or refines it into the appropriate record instead of retaining duplicate conversation summaries.

Information has a global, domain, project or task scope, independent of its physical location and type. Store it at the broadest scope where it remains valid and authorized. A project-specific lesson can become reusable domain knowledge once its wider applicability is established.

Context files use Markdown with lightweight YAML front matter. Each Kijun context record, including the profile, identifies its `type`, `scope` and `purpose`. A `subject` identifies the applicable domain, project or task when needed. Update dates, verification dates, source references, tags and related records can be included where useful. AI maintains meaningful metadata and relationships as it works. The content structure follows the purpose of the record rather than a fixed template. Existing authoritative documents do not need to be converted to this format.

Markdown links and optional relationship metadata prepare context for graph-based discovery. They describe meaningful connections without requiring a manually maintained registry, backlinks or graph. Credentials, secrets, temporary files, execution logs, caches and active session state remain outside durable context. Personal or private information must not be copied into shared project records without authorization.

### Discovery

At initialization, interactive sessions resolve the main context directory independently of the working directory, load the essential profile and identify the working environment, available capabilities and relevant scope. General sessions retrieve information across activities and projects as needed; focused sessions also discover the relevant project context. Workers and reviewers receive only the context necessary for their assignments.

During work, AI automatically searches relevant directories, filenames, metadata, content and references before asking the user to repeat information. The profile identifies working directories, project locations and other user-specific resources. AI uses these and available project records to locate a requested project, inspect its current state and retrieve its context. Project references can help discovery without a mandatory registry.

AI follows authoritative sources rather than relying on summaries when accuracy or freshness matters. It investigates contradictions, checks time-sensitive information when relevant and reports unresolved limitations. If the necessary context cannot be located or distinguished reliably, AI asks for clarification only when it prevents responsible progress.

Optional discovery integrations can provide indexes or knowledge graphs across main and project context or other authorized project resources. AI is responsible for automatic generation and maintenance of these derived representations; the user never needs to maintain nodes or relationships manually. Inferred relationships remain distinguishable from established ones and lead back to original evidence.

Graphs and indexes are discovery aids, not authoritative context. Corrections belong in the original records, and derived data reflects those changes through regeneration or updates. Generated data remains separate from durable context and must be rebuildable. When a graph or index is unavailable or stale, AI can retrieve information directly from the original files. No database, graph engine or indexing service is required.

### Management

AI uses the context-management skill to maintain context throughout the lifecycle of work. Meaningful events trigger updates rather than requiring explicit requests or relying only on session-end summaries.

Relevant events include an established preference, a confirmed decision, material work progress, a completed assignment, a validated finding, a correction or a change that makes existing information obsolete. Before retaining information, AI evaluates its lasting usefulness, reliability, applicable scope, existing records and authorization. Incidental feedback such as dissatisfaction with a particular paragraph should not automatically become a permanent preference.

AI updates information where it belongs. It adds a record when useful knowledge is missing, refines an existing record when information changes, consolidates overlapping information and removes obsolete or redundant material when justified. If no lasting change is needed, it leaves context unchanged. Information promotion moves or refines validated knowledge into a broader applicable scope while retaining necessary references and project-specific evidence.

Work context reflects material state changes as they occur, including unfinished work and preliminary findings, without representing them as accepted decisions. Maintaining and verifying necessary persistent updates is part of completing work, including delegated assignments. If an update cannot be made or verified, AI reports that limitation rather than claiming continuity has been established.

To coordinate concurrent updates, AI reads the current record before editing, changes only the relevant information, preserves unrelated changes and uses available concurrency protections. Conflicts are investigated rather than silently overwritten. Significant updates to shared or authoritative records respect the user's access and disclosure boundaries.

AI retains information for as long as it remains useful, reliable and authorized rather than enforcing a fixed retention period. It revisits records when they are used or new evidence warrants refinement. Version control can help preserve useful history and reversibility, but removing a file does not necessarily remove prior versions or information already disclosed.

Feedback and experience also inform improvements under the evolution policy. AI distinguishes a personal preference, a project decision, a reusable lesson and a weakness in Kijun itself, making the corresponding improvement at its source instead of recording the same information in multiple places. Future sessions benefit through shared resources and selective discovery without loading all previous work.
