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

Context is a working knowledge system, not an archive of conversations. AI discovers and maintains information as part of ordinary work so useful knowledge, decisions and progress remain available across sessions and harnesses.

### Organization

Context is maintained at two levels:

- **Main context** - user-owned context in `~/.kijun/`, optionally overridden through `KIJUN_CONTEXT_DIR`. It remains independent of the Kijun repository and can use separate version-controlled storage.

- **Project context** - information specific to a project, maintained in its repository or other authoritative project records. When a dedicated context directory is needed, `.kijun/` within the project is the default. Existing projects do not need to be reorganized.

The main context starts with:

```text
~/.kijun/
├── profile.md
├── work/
├── knowledge/
└── interaction/
```

Project context can use the work, knowledge and interaction directories where useful. Further organization develops according to need. Kijun remains usable without an initial context directory or populated profile; AI establishes missing context progressively as reliable information becomes available, without inventing preferences.

Four context types determine where information belongs:

- **Personal** - essential information in `profile.md`: background, communication and working preferences, environment, resource locations and user-specific standing authority already granted. Reference further details as needed. Personal information remains in the main context; project conventions belong to project context.

- **Work** - responsibilities, priorities, plans, progress, decisions and outstanding work. Main context provides the overall picture; project context contains detailed records. Existing project documentation and management systems remain authoritative. References and dated summaries support discovery without duplicating project state. Simple Markdown records suffice when no project management system exists.

- **Knowledge** - established information, findings, procedures, solutions and validated lessons, including evidence, applicability and useful unsuccessful approaches.

- **Interaction** - significant requests, commitments, feedback, observations and unresolved questions with lasting value that do not yet belong in another context type. Move or refine established preferences, decisions and lessons into the appropriate record rather than retain duplicate summaries.

Information has a global, domain, project or task scope, independent of its location and type. Store it at the most appropriate scope where it remains useful, valid and authorized. More specific applicable information normally guides work within existing restrictions; specificity alone does not override stronger evidence, explicit user restrictions or policies.

Every Kijun context record, including the profile, uses Markdown with YAML front matter containing `type`, `scope` and `purpose`, plus `subject` when applicable to a domain, project or task. Update and verification dates, source references, tags and related records can be added as needed. AI maintains meaningful metadata and relationships. Record structure follows its purpose; existing authoritative documents need not be converted.

Markdown links and optional relationship metadata prepare records for graph-based discovery. No manually maintained registry or backlinks are required. Credentials, secrets, temporary files, execution logs, caches and active session state remain outside durable context. Private information must not be copied into shared project records without authorization.

### Discovery

Interactive sessions resolve the main context independently of their working directory, load the essential profile when available and discover their environment, capabilities and scope. General sessions retrieve information across activities; focused sessions also discover project context. Workers and reviewers receive only necessary, authorized assignment context.

AI automatically searches relevant directories, filenames, metadata, content and references before asking the user to repeat information. It uses locations from the profile and available project records to discover projects and inspect their current state, without requiring a project registry.

AI consults authoritative records when accuracy matters, refreshes relevant context during active sessions and checks time-sensitive information before relying on it. It investigates contradictions, reports unresolved limitations and asks only when missing or ambiguous information prevents responsible progress.

Optional integrations can provide indexes or knowledge graphs across authorized main and project context and project resources. AI manages their generation and maintenance automatically; the user never needs to maintain nodes or relationships manually. Inferred relationships remain distinct from established ones and refer back to original evidence. Derived representations respect the access and disclosure boundaries of their sources.

Graphs and indexes aid discovery but are never authoritative. AI corrects original records and updates derived data to reflect changes and removals, avoiding reliance on stale or no longer authorized information. Generated data remains separate from durable context and must be rebuildable. Direct file discovery remains available if an index or graph is missing or stale. No database or indexing service is required.

### Management

AI uses the context-management skill throughout the work. Meaningful events automatically trigger a context assessment and any necessary updates, without explicit requests or dependence on session-end summaries.

Events include established preferences, confirmed decisions, material progress, completed assignments, validated findings, corrections and obsolete information. AI assesses lasting usefulness, reliability, scope, existing records and authorization. Incidental feedback does not automatically establish a permanent preference.

AI adds missing knowledge, refines changed records, consolidates overlap and removes obsolete or redundant information when justified. If nothing durable changes, it makes no update. Validated knowledge can be promoted to a broader applicable scope, preserving relevant references and project-specific evidence. User corrections are reflected in affected authoritative records and references rather than appended as contradictions.

Work context reflects material state changes as they occur, without waiting for acceptance, distinguishing unfinished work and preliminary findings from accepted decisions. Identifying, saving and verifying necessary persistent updates is part of completing work, including delegated assignments. AI reports any update that cannot be made or verified.

Before editing, AI reads the current record, preserves unrelated changes, modifies only relevant information and uses available concurrency protections. Conflicts are investigated rather than silently overwritten.

AI retains useful, reliable and authorized information without fixed retention periods, revisiting records when used or when new evidence warrants refinement. Version control can support history and reversibility; deletion does not necessarily remove prior versions or information already disclosed.

Lessons about how Kijun works inform shared Core improvements under the evolution policy. Personal preferences, project decisions and reusable knowledge remain at their appropriate sources rather than being duplicated. Future sessions benefit through selective discovery, not loading all previous work.

## 3. Integrations

Integrations make available capabilities accessible to AI without coupling Kijun to particular tools. A suitable AI harness is required, but it can be a command-line, desktop, web or other AI environment that supports the relevant Core resources and context access. Kijun does not require a separate execution engine, service registry or integration manager.

### Capabilities

Default behavior relies on the current harness and its environment. Optional capabilities improve convenience and efficiency without changing the methodology. The following groups describe what integrations can provide, not mandatory implementations:

- **Interaction** - text input and output are the default. Voice input, spoken responses and asynchronous notifications are optional. Input and output tools can operate independently of Kijun; additional integration guidance is needed only when AI must discover or control them. Where supported, the user can switch between voice and text and interrupt playback. Spoken responses can follow the user's preferences without reading unnecessary technical output aloud.

- **Workspace** - discover working directories, projects and existing sessions. AI can start work from any accessible directory, establish its scope and access relevant project resources. A general workspace, project locations and preferred layouts are defined in user context, not imposed by Kijun. Where supported, AI opens or resumes a focused workspace with the preferred layout on request, preserving the general session and avoiding unnecessary duplicate workspaces. Otherwise, work continues in the current environment where possible.

- **Execution** - perform work in the current session by default. Available capabilities may support independent agents or sessions, parallel and background work, scheduling, event triggers, progress monitoring, guidance, cancellation and resumption. Independent work can continue without interrupting the originating conversation and, where supported, survive its closure.

- **Work management** - discover and maintain goals, plans, work items, progress, decisions and dependencies through existing authoritative project records or simple Markdown files. A separate project management system is optional. Work items and execution assignments are distinct: neither requires the other.

- **Information access** - retrieve and search context, project files, external sources and other authorized resources through available filesystem, application, network or connector capabilities. Use simple file and metadata searches by default; optional discovery integrations may provide enhanced search, indexes or knowledge graphs.

AI discovers capabilities from its harness, environment, user context and enabled integration resources. It distinguishes configured preferences from capabilities that are actually available, authorized and usable. Default native behavior is sufficient when it meets the needs of the work. AI uses the user's preferred enabled integration when appropriate and available; otherwise it selects a suitable native capability, alternative or simple fallback.

Delegated assignments should have discoverable status and results. Where supported, AI can determine whether work is awaiting execution, running, completed, blocked, failed or cancelled, locate deliverables, provide additional guidance and receive notifications. These are conceptual states, not required implementation names. Before restarting uncertain work, AI checks existing execution state to avoid duplication. Execution completion does not imply verification or acceptance.

### Installation

The repository separates universal resources from optional extensions:

```text
kijun/
├── core/
│   ├── AGENTS.md
│   ├── policies/
│   ├── skills/
│   └── agents/
├── integrations/
├── extensions/
│   ├── skills/
│   ├── agents/
│   └── integrations/
├── docs/
├── setup.sh
├── README.md
└── LICENSE
```

The `integrations/` directory provides reusable, tool-independent integration guidance and resources only when needed. Kijun introduces no mandatory integration implementations or universal adapter layer. A tool can be used directly if its available capabilities are sufficient.

The `extensions/` directory contains optional specialized resources that complement the default system, including author-maintained workflow skills, agents and tool-specific integrations. Extensions can be reused by other users but are not part of the universal installation. Individual preferences and private information remain in context. Extensions are not a separate architectural component.

`setup.sh` installs only universal resources. It uses `~/.agents/` as the preferred shared discovery location where supported, with symbolic links to the repository rather than duplicated resources. Users manually enable desired extensions, including harness-specific links, configuration adaptations or supporting scripts. Once enabled and properly configured, these resources are discovered and used automatically. Other user-defined extension locations can also be supported.

Setup is selective, repeatable, transparent, non-destructive and reversible. It preserves unrelated configurations and runtime data, reports conflicting destinations instead of silently overwriting them, and removes only installation-managed resources when reversed. Linked resources reflect repository changes subject to the harness's loading behavior. Installation does not require populated context, registered projects or background services.

### Compatibility

Tool independence does not guarantee that every harness discovers all Kijun resources natively. A compatible environment can use them directly; other environments may need manual configuration or an optional integration extension. Tool-specific adaptations remain separate from universal guidance, and replacing a tool does not require changing the methodology.

Unavailable optional capabilities should reduce convenience or efficiency rather than prevent unrelated work. AI continues with suitable alternatives within existing authority and reports material limitations. It may suggest a missing capability or configuration when useful, but does not silently install additional tools, expand permissions or introduce material cost, risk or information disclosure. If a necessary capability is unavailable, AI identifies the limitation instead of claiming an equivalent outcome.

For example, self-review and evidence-based verification can continue without an independent reviewer, but must not be presented as independent review. Synchronous work is not background execution, and a response in the current session is not an asynchronous notification. Direct context discovery remains available without a graph or index.

The underlying systems own their configuration, model and session runtime, workspace and application state, execution status, project records, generated discovery data, credentials, temporary files, logs and caches. AI retrieves and uses relevant information without maintaining duplicate runtime or project records. Durable context retains useful outcomes at their authoritative locations.

Integration capabilities and extensions respect Core policies and user authorization. Underlying tools provide technical permissions and isolation where supported; agents receive only the access necessary for their assignments. Integrations cannot expand authority, weaken restrictions or make unrelated work dependent on their availability.
