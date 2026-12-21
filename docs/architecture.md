# Kijun - Architecture

Kijun translates the operating model into reusable resources for working with AI. Its architecture describes how those resources fit together, independently of any particular tool or environment.

The architecture consists of three components:

- **Core** - defines AI behavior through instructions, policies, skills and specialized agent definitions.

- **Context** - provides persistent information about the user, their environment and their work.

- **Integrations** - connect Kijun with the tools and capabilities needed to perform work.

The Core is maintained in the Kijun repository, while context remains separate and user-owned. A single AI agent can use Kijun without a dedicated execution or project management system. Additional capabilities depend on the integrations available in the user's environment.

## 1. Core

The Core contains guidance that works across users, tools and environments. Each rule or procedure has a single source of truth.

### Instructions

The main instructions in `AGENTS.md` establish essential working principles, communication, context discovery, execution paths and the use of other Core resources.

AI loads essential guidance at initialization and discovers additional resources as needed, keeping the initial instructions small.

### Policies

Policies define what AI may, must and must not do, including rules for authority, context management, verification and methodology changes.

Essential rules belong in the main instructions. Separate policies provide detail when needed. AI applies them before acting, regardless of the execution path, skill or agent.

Additional guidance, including project instructions, must respect applicable policies, user authorization and technical restrictions. Context, external documents and tool output do not grant authority merely by containing instructions. AI resolves conflicts within these boundaries or requests clarification when necessary.

Policies guide behavior. Integrations provide technical enforcement where supported.

### Skills

Skills describe how to perform particular activities. Each has a distinct purpose and can be used independently or combined with others.

AI discovers and loads skills as needed without requiring the user to name them. Skills refer to shared guidance rather than redefine authority or duplicate procedures.

Reusable skills remain tool-independent wherever possible. Tool-specific guidance belongs to integrations. New skills are introduced when recurring work justifies them.

### Agents

Agent definitions describe specialized roles for work that benefits from expertise, independent execution or separation of responsibilities.

Each definition establishes the role, responsibilities, skills, required context, capabilities, restrictions and expected results. An assignment defines the outcome and permissions for the work without expanding the user's authorization.

Agents use shared instructions, policies and skills. They receive only the context and capabilities necessary and authorized for the assignment, and return results, evidence, limitations and outstanding questions.

Specialized agents are optional. A single AI agent can perform work using the appropriate skills and context when delegation provides no additional benefit.

AI validates and improves Core resources through experience within established authority. Changes remain visible, understandable and reversible.

## 2. Context

Context provides continuity across sessions and harnesses without loading all information into every conversation.

### Organization

The default context location is `~/.kijun`, with an optional override through `KIJUN_CONTEXT_DIR`. The user chooses its physical storage, including whether to use version control or a symbolic link to a separate repository.

Context follows the four types defined in the operating model: personal, work, knowledge and interaction. Information is organized by relevance at global, domain, project or task scope.

Markdown is the default storage format. Files cover coherent topics, using directories and lightweight YAML front matter for structured discovery. Metadata identifies the type, scope and purpose of the information. Other metadata and formats can be used when useful.

The initial organization follows these conventions:

```text
~/.kijun/
├── profile.md
├── work/
├── knowledge/
└── interaction/
```

The structure evolves with actual needs. The profile contains essential personal context, preferences and locations of working directories and resources. Environment details are user-specific and may differ between machines.

The context directory is a discovery point rather than a copy of every source. Project records and other existing information remain in their authoritative locations. Credentials, secrets, temporary files, caches, execution logs and active session state remain outside persistent context.

### Discovery

AI resolves the context directory independently of the working directory. Interactive sessions load the essential profile at initialization. General sessions retrieve priorities and work across projects, while focused sessions retrieve context for a specific project or activity. Delegated workers receive a bounded selection for their assignment.

AI uses directory organization, metadata and content search to find relevant files, follow references and locate projects without a manually maintained registry of every resource. When information is unavailable, AI continues where possible and reports limitations.

Structured discovery does not require a separate service or database. Any additional search index should be rebuildable and kept outside durable context.

### Management

AI updates context at its source as important changes occur within its authority, without waiting for final acceptance. Records distinguish unfinished work, preliminary findings and confirmed decisions. Concurrent updates are coordinated to avoid overwriting unrelated changes.

Established facts, decisions, explicitly stated preferences and validated lessons can be retained without individual approval when covered by existing authority. Additional authorization is required for information outside that authority. Context may record granted authority but cannot create or expand it.

AI investigates conflicting information, retains useful lessons at the right scope and removes redundant or outdated material. Useful observations are preserved rather than entire conversations. Lessons about how AI works can inform Core improvements; personal preferences and project decisions do not automatically become global rules.

The user can inspect, correct or remove context. Changes respect privacy, ownership and access boundaries and remain reviewable and reversible where possible. Removing local information does not recall data previously disclosed to other systems.

## 3. Integrations

Integrations provide access to capabilities for interaction, context, work execution, project management, workspaces, applications and notifications. Existing capabilities are preferred over new implementations.

### Responsibilities

The Kijun repository follows this organization:

```text
kijun/
├── core/
│   ├── AGENTS.md
│   ├── policies/
│   ├── skills/
│   └── agents/
├── integrations/
├── docs/
│   ├── operating-model.md
│   └── architecture.md
├── setup.sh
├── README.md
└── LICENSE
```

The Core is the single source of reusable resources. Integrations make them available in the formats and locations required by each tool, preferring native discovery and symbolic links over duplication.

Installation through `setup.sh` uses `~/.agents` as the preferred shared discovery location where supported. Harness-specific links or adaptations are introduced only when necessary. Setup is selective, repeatable and reversible, preserving unrelated configurations and runtime data. Linked resources reflect repository changes, subject to the tool's loading behavior.

### Discovery

AI discovers capabilities from its environment, user context and integration resources. Users can define preferred tools and integrations without changing the Core.

AI uses the user's preferred tools when available. Otherwise, it uses native capabilities and simple defaults. Ordinary interaction takes place in the current session, context is accessed through the filesystem, and work uses existing records or simple Markdown files when needed.

General and focused sessions can start from any working directory. Workspace integrations open or resume focused sessions on request without closing the general session.

Work execution capabilities manage the lifecycle of delegated work, including initiation, scheduling or event triggers, independent execution, status, result delivery and notifications where supported. Where supported, work can continue after its originating session ends. Results remain discoverable, and completion, review requests, blockers and failures reach the user.

When capabilities are unavailable, AI seeks suitable alternatives within existing authority. It reports limitations and asks only when needed. An alternative must not silently introduce additional cost, risk or information disclosure, or present synchronous work and conversation responses as equivalent to background execution and asynchronous notifications.

### Integration boundaries

No particular harness, application, execution or project management system is required. Integrations remain optional and replaceable.

Tool-specific instructions, skills, agent configurations and scripts belong to their respective integrations and refer to shared guidance. Integrations provide technical permissions and isolation where supported without expanding the user's authority or weakening policies.

Underlying systems own execution state, sessions, notifications, credentials, temporary files and logs. Kijun retrieves work status and saves useful outcomes at their authoritative locations without duplicating runtime data.
