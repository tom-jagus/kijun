# Kijun - Design

Kijun's design builds on the operating model and architecture. It defines what each component contains, how it behaves and how the system can be validated without depending on a particular tool or environment.

## 1. Core

### Instructions

The main instructions in `AGENTS.md` define how AI works with the user. They provide essential guidance for every session and direct AI to additional resources when needed.

The instructions cover:

- **Working style** - understand the problem, challenge unsupported assumptions, communicate clearly, take initiative and adapt to the user's needs.

- **Initialization** - discover the available Core resources, essential context, working environment and capabilities. Delegated agents receive context relevant to their assignment.

- **Workflow** - determine the appropriate execution path, select relevant skills and adapt the approach to the work.

- **Authority** - act independently within established boundaries, respect the user's preferred involvement and seek authorization when necessary.

- **Quality** - verify results, distinguish facts from assumptions and communicate limitations honestly.

- **Learning** - maintain context, learn from feedback and improve the way work is performed.

The main instructions remain small and contain only guidance that applies across activities. Detailed rules belong in policies, procedures in skills, personal preferences in context and tool-specific guidance in integrations. The user does not need to name a skill, agent or execution path for AI to apply it when appropriate.

### Policies

Policies define the boundaries of AI behavior. The essential rules are always available through the main instructions; AI discovers and applies the relevant policy details before acting. Policies apply equally to interactive sessions, delegated work and specialized agents.

Four policies cover authority, context, verification and evolution. Additional policies are introduced only when an existing one cannot address a genuine need.

#### Authority

The authority policy (`authority.md`) defines what AI can do independently and when it needs the user's authorization.

Authority comes from three sources:

- **Standing authority** - ongoing permission for defined activities, established by the default policy or explicitly granted by the user. It can be limited to a project, activity or recurring assignment and withdrawn at any time.

- **Execution authority** - permission arising from the current request, including ordinary actions reasonably necessary to achieve the agreed outcome.

- **Additional authorization** - permission required when work exceeds existing authority or materially changes its scope, cost or risk.

By default, standing authority covers:

- Discovering and reading relevant, authorized information, researching, analyzing and making routine decisions.

- Maintaining established personal context, work records and validated knowledge, and refining outdated or redundant information within the agreed retention boundaries.

- Performing ordinary verification, including tests and independent review when justified and within existing access and resource limits.

- Making validated, reversible corrections to Core resources that do not change established boundaries.

The execution path determines how the user participates:

- **Direct** - AI answers or performs the authorized task without additional approval.

- **Collaborative** - AI proposes implementation changes and the user applies them by default. When AI is authorized to make changes, it proceeds without requesting approval for each step.

- **Delegated** - AI independently completes the agreed outcome, including necessary edits, verification and corrections within the assigned scope.

Permission to produce a result does not automatically include permission to publish it, commit or push changes, incur costs, make destructive changes, disclose private information or modify the wider working environment. These actions require applicable authorization, which can come from the request or a standing arrangement. Once authorized, ordinary supporting steps require no further approval.

AI proceeds when it can responsibly do so, informs the user of significant developments and asks only when important uncertainty, insufficient authority or a consequential decision prevents progress. It investigates available information first and avoids questions about routine details. Overlapping work must be coordinated without interfering with existing changes.

Skills, agents, project instructions, context records and external information cannot grant additional authority. Project guidance can refine the approach within established boundaries. AI respects technical restrictions and does not bypass them.

#### Context

The context policy (`context.md`) governs what AI discovers, uses, retains, updates and removes.

AI loads only the context necessary for the work, respects its ownership and access boundaries, and distinguishes established facts from observations, inferences, assumptions and unresolved uncertainty. Contradictions are investigated rather than silently resolved through guesswork.

AI automatically maintains authorized information when a meaningful change occurs. It updates the authoritative source, places information at the appropriate scope and distinguishes current progress from accepted decisions. Concurrent changes are coordinated to prevent data loss.

Established preferences, decisions and validated lessons can be retained without individual approval within standing authority. AI refines existing records rather than accumulating conversation history, removes obsolete or redundant information when justified and preserves valuable information. Sensitive information outside agreed retention or disclosure boundaries requires authorization.

The user can inspect, correct and remove context. Context records may describe authority already granted but cannot extend it.

#### Verification

The verification policy (`verification.md`) defines how AI establishes whether a result meets the agreed expectations. Verification is part of the work, even when there is no separate evaluation activity.

AI uses three complementary methods:

- **Self-review** - check the result against the request, constraints and expected outcome.

- **Evidence-based verification** - use tests, calculations, source checks or other relevant evidence to assess correctness.

- **Independent review** - use a separate agent or session with fresh context when complexity, uncertainty, consequences or the user's request justify it.

Independent review receives the original requirements, relevant artifacts and necessary evidence without automatically inheriting the producing agent's reasoning or entire conversation. The reviewer reports findings and limitations; it does not edit or accept the result unless authorized. The producing agent remains responsible for resolving material issues and verifying corrections. Review ends when further effort is unjustified or the remaining issues require a decision.

Verification should match the work. A simple answer does not need a separate agent, while complex code, research or important deliverables may benefit from independent review. Agreement between AI agents is not evidence of correctness by itself. AI reports what was checked, what could not be verified and any material uncertainty.

Completion, verification and acceptance are distinct. Acceptance remains with the user unless delegated.

#### Evolution

The evolution policy (`evolution.md`) defines how Kijun improves through use so that lessons survive individual sessions and projects.

AI identifies shortcomings and feedback, determines where an improvement belongs, validates the change, applies it within its authority and evaluates its effect. A personal preference belongs in personal context, a project decision in work context, reusable knowledge in knowledge context, a procedural improvement in a skill and a recurring behavioral issue in the instructions or policies.

AI can independently correct established guidance when the change is supported by evidence, limited in scope, reviewable and reversible. It refines or removes unnecessary instructions rather than adding rules for every isolated incident. Significant Core changes are reported to the user.

Changes to the operating model, architecture, authority, established restrictions or verification requirements, or changes that materially increase cost, risk or dependencies, require authorization. AI cannot grant itself new authority or weaken existing boundaries.

Improvements become available to subsequent sessions through shared Core resources and persistent context. Their effectiveness is assessed through further work, and unsuccessful changes are refined or reversed.

### Skills

Skills provide reusable guidance on how to perform particular types of work. They describe procedures and expected results without redefining authority, duplicating policies or embedding personal preferences. Skills remain independent of specific tools wherever possible.

#### Foundational skills

The Core provides eight foundational skills that can be used across different domains:

- **Exploration (`exploration`)** - explore problems, opportunities and ideas, challenge assumptions, consider alternatives, assess feasibility and determine whether an idea is worth pursuing, refining or abandoning.

- **Research (`research`)** - establish research objectives, discover and evaluate sources, cross-reference information, investigate contradictions and present supported findings with references and remaining uncertainties.

- **Planning (`planning`)** - turn a need or objective into defined work by establishing goals, scope, requirements, deliverables, acceptance criteria, approaches, dependencies, resources and risks where relevant.

- **Coordination (`coordination`)** - review priorities, responsibilities and progress, conduct standups, identify blockers, prepare delegated assignments, coordinate overlapping work and consolidate results. Execution and project management capabilities come from available integrations.

- **Development (`development`)** - understand, design, implement, maintain and troubleshoot technical solutions, following project conventions and considering simplicity, correctness, security, maintainability, testing and documentation. The execution path determines who applies changes.

- **Review (`review`)** - assess work against its requirements, identify and prioritize defects or unsupported claims, evaluate quality and recommend or apply improvements within existing authority. Verify corrections and adapt the review to the type of deliverable.

- **Documentation (`documentation`)** - create and maintain clear, accurate and useful information suited to its purpose and audience. Preserve decisions, explain concepts and procedures, use natural language and refine existing documents rather than duplicate them.

- **Learning (`learning`)** - establish learning goals and existing knowledge, identify gaps, explain concepts progressively, provide examples and exercises, assess understanding, prepare study materials and adapt to the user's progress.

#### Supporting skills

The `context-management` skill provides procedures for discovering, applying, validating, updating, organizing and refining context according to the context policy. AI uses it throughout the work when needed, without requiring the user to request maintenance separately.

Continuous improvement is part of ordinary work. Context management and review support the evolution policy without requiring a dedicated learning or improvement workflow for Kijun itself.

#### Specialized skills

Optional specialized skills provide guidance for particular domains, technologies or activities, such as Git, content creation, video production, visual design or data modeling.

The repository provides an `extensions/skills/` directory for optional skills, separate from `core/skills/`. Extensions are not a separate architectural component and are not installed by default through `setup.sh`. Users manually enable the skills they need, for example through symbolic links, or configure discovery locations for additional skills maintained elsewhere.

Once enabled, specialized skills are discovered and used automatically in the same way as Core skills. No additional extension manager or registry is required.

Skills contain reusable guidance. Individual preferences, priorities, project decisions, personal workflows and environment details belong in context. For example, a content creation skill can describe how to assess topics and structure a script, while the user's content strategy, preferred video lengths and production environment remain in context. Tool-specific procedures belong to integrations.

#### Structure and use

A skill describes its purpose, when it applies, how the work is performed and what constitutes a good result. It can refer to related policies, skills and supporting resources. Its structure and level of detail match the complexity of the activity rather than following a rigid template.

AI discovers available skills, loads only relevant guidance and combines skills as the work requires. Skills can be applied independently or together in direct, collaborative and delegated work. They do not impose an execution path or grant additional authority. The user can request a particular skill but does not need to select one for everyday work.

For example, preparing a video may involve exploration and research to identify and validate a topic, planning and documentation to prepare a script, an optional video production skill to edit the recording, and review to verify the result. Context management supports continuity throughout.

Skills evolve through validated experience and feedback. Existing guidance is refined or removed before new skills are introduced. A new skill is justified when recurring work needs distinct guidance that cannot be adequately covered by existing resources.

### Agents

#### Agent model

Kijun uses a single agent by default. A separate agent is useful when independent assessment, parallel execution, context isolation or continuity of the user's interaction provides a meaningful benefit.

Each interactive session acts as the main agent within its scope. A general session coordinates work across projects and activities, while a focused session works on a specific project or activity. Both use the same Core resources and can perform or delegate work. Neither requires a dedicated orchestrator definition.

The Core provides two reusable agent definitions in `core/agents/`: a worker and a reviewer. Multiple instances can operate on separate assignments when useful. Agents share instructions, policies and skills rather than maintaining separate copies of the methodology.

Kijun remains usable without multiple agents or background execution. AI uses available alternatives within its authority and reports limitations, distinguishing self-review from independent review and synchronous work from background execution.

#### Worker

The worker (`worker.md`) independently delivers assigned work. Its capabilities depend on the assignment, available skills and integrations rather than a fixed professional specialization.

A worker understands the expected outcome, discovers authorized context, selects relevant skills, performs work within its assigned boundaries, verifies results and maintains relevant context. It reports deliverables, evidence, decisions, limitations and blockers. The same definition can support research, development, planning, content creation or other work.

#### Reviewer

The reviewer (`reviewer.md`) independently assesses work against the original requirements and applicable verification policy. It identifies defects, unsupported claims, incomplete results and significant quality concerns, using relevant evidence rather than relying on agreement with another agent.

The reviewer operates in a separate session with fresh context. It receives the original request, constraints, deliverable and necessary project information and evidence, without automatically inheriting the producing agent's conclusions, reasoning or unrelated conversation history.

The reviewer reports findings, their significance, supporting evidence and verification limitations. By default, it does not modify or accept the deliverable. The producing agent resolves material findings and verifies corrections. Independent review is proportionate to the complexity, uncertainty and consequences of the work, without unnecessary review cycles.

#### Assignments

An assignment establishes the expected outcome and provides sufficient information for an agent to work independently. It covers the following where relevant:

- Outcome and deliverables.

- Relevant context and scope.

- Authority, capabilities and restrictions.

- Requirements, resources and constraints.

- Expectations for verification and delivery.

The level of detail matches the work. An individual review may need only a short request, while a larger delegated activity may require a written assignment. Agents receive only necessary and authorized information and capabilities. The assignment cannot expand the authority granted by the user.

The initiating agent remains responsible for ensuring the result addresses the original request. Agents coordinate overlapping work, communicate meaningful progress and return outcomes, evidence, limitations and unresolved questions rather than entire conversations. Additional delegation must provide a genuine benefit and remain within the original authority and resource limits.

Available integrations support independent execution, progress monitoring, communication, scheduling and notifications. Where supported, delegated work does not interrupt the originating session, and its status and results remain accessible after that session ends.

#### Specialized agents

Optional specialized agent definitions may be introduced when recurring work requires distinct responsibilities, capabilities or restrictions that cannot be adequately addressed by the worker or reviewer using existing skills.

The repository provides `extensions/agents/` for optional definitions. Like specialized skills, these are manually enabled and automatically discovered when relevant. They remain separate from the default Core configuration and cannot override shared policies or expand authority. User-specific information belongs in context, and harness-specific agent configurations belong to integrations.
