# Witboost Platform AI Toolkit

Build and evolve Witboost tech adapters and templates with your AI coding agent.

The toolkit provides Agent Skills that guide requirements gathering, design, implementation, and review.

## Available skills

| Skill | When to use it |
| --- | --- |
| [`witboost-tech-adapter`](skills/witboost-tech-adapter/SKILL.md) | Create an adapter, understand existing behavior, design a feature, implement an agreed change, review code, or validate lifecycle operations. |
| [`witboost-template`](skills/witboost-template/SKILL.md) | Create templates and edit templates, add or remove wizard fields, connect descriptors to a tech adapter, or assemble a Blueprint. |
| [`witboost-router`](skills/witboost-router/SKILL.md) | Choose the right domain skill when the target is unclear, or coordinate work across tech adapters, templates, and policies. Policy workflows are not defined yet. |

## Install

You need a coding agent that supports Agent Skills.

From the workspace where you want to work, install the skills from the same release as the CLI:

```bash
TOOLKIT_VERSION=0.4.0
npx skills@1.11.0 add "agile-lab-dev/witboost-platform-ai-toolkit@v${TOOLKIT_VERSION}" \
  --skill witboost-router \
  --skill witboost-tech-adapter \
  --skill witboost-template
```

Select your coding agent and **Project** scope when prompted. This creates `skills-lock.json` in the current workspace and makes the setup reproducible. Use **Global** only for personal skills that should be available across all your workspaces.

Use the pinned installer and an explicit release tag: an unpinned source or an older installer can leave the lock without the `ref` required by `setup`. Run skill installation and workspace setup from the same directory.

### Migrating from 0.3.x

Release `0.4.0` renames the router skill from `witboost-toolkit` to `witboost-router`. Re-run the installation above with Project scope in your existing workspace, then run `setup` and `doctor` with CLI version `0.4.0`. Remove the obsolete `witboost-toolkit` skill with `npx skills@1.11.0 remove witboost-toolkit` if it is still installed.

The CLI executable remains `witboost-toolkit`, and the workspace manifest remains at `.witboost-toolkit/manifest.json`. No asset repositories need to be recreated.

You can install all the skills, or just the ones you need.

Once installation is complete your skills will be available to your coding agent. As an example, in VS Code you can use them by typing `/witboost-<name of the skill>` in the Copilot chat input box.

### Configure the Witboost Workspace

As member of the platform team, you will probabily deal with multiple templates, tech adapter and policies. We reccomend you to create a workspace where all of these entities live together, this will boost the accuracy of your coding agent: policies, templates and tech adapter are tightly linked together. A new feature on a template might imply an evolution of the policies, as well as a change in the tech adapter. 
Having all of this placed within the same "workspace" would allow your coding agent to have an olistic view of the platform.

You can leverage the following commands to prepare the structure of your workspace.

```bash
TOOLKIT_VERSION=0.4.0
npx @witboost/platform-team-ai-toolkit@"${TOOLKIT_VERSION}" setup --dir .
npx @witboost/platform-team-ai-toolkit@"${TOOLKIT_VERSION}" doctor --dir .
```

If `setup` fails, resolve its errors before running `doctor`: the workspace manifest is created only after setup succeeds.

This will be the result.

```text
~/witboost-workspace/
├── .agents/skills/             # location varies by selected coding agent
├── skills-lock.json
├── tech-adapters/
├── templates/
└── policies/
```

You can now open with workspace with your IDE and start your development process.

## Choose a skill or work across domains

Use `witboost-router` when you are unsure which domain skill to invoke or when a change spans multiple asset repositories:

```text
/witboost-router Add a retentionDays field to our template and support
it in the related tech adapter. Identify the repositories involved,
their contracts, and the changes needed before implementation.
```

The router identifies the target entities, repositories, and lifecycle activity, then selects the appropriate domain skills. It does not replace them or add a mandatory step: invoke `witboost-tech-adapter` or `witboost-template` directly when the target is already clear.

The router skill guides the AI agent. The separate workspace CLI handles setup, workspace checks, and tech adapter scaffolding.

## Work on a tech adapter

Choose the activity that matches your task. These are independent entry points, not a required sequence: you can create a repository, understand an existing adapter, extend its behavior, or request a review directly.

For an existing adapter, open its repository or tell the agent where it is. Only repository creation requires the [Witboost working folder configured above](#configure-the-witboost-workspace).

### Create a new repository

Use when starting a new adapter. Tell the skill the language, adapter name, and working folder:

```text
/witboost-tech-adapter Create a Java tech adapter named my-adapter.
```

**What you get:** a repository at `tech-adapters/my-adapter/`, created from the approved scaffold, with independent Git history and a record of its origin.

The scaffold is a starting point, not a working integration. Continue with design when needed.

### Understand existing behavior

Use when an existing adapter's behavior is unclear or insufficiently documented.

```text
/witboost-tech-adapter Assess this adapter's provisioning and teardown behavior.
```

**What you get:** a scoped assessment in `docs/assessment/ASSESSMENT.md`, including evidence, contract gaps, and missing test coverage.

The skill establishes the installed Witboost version and the relevant Tech Adapter features.

### Define or extend the architecture

Use for a new adapter or when an existing adapter needs to support new component types or broader lifecycle scope.

```text
/witboost-tech-adapter Help me define or extend this adapter's architecture.
Read the existing code and design documents first, if present.
Ask me about the target platform, component types, resource mappings,
and lifecycle operations not already covered.
```

**What you get:** an agreed architectural baseline in `docs/HLD.md`, covering component mappings, lifecycle scope, and integration boundaries, with accepted decisions recorded in `docs/decisions/DECISIONS.md`.

High-level design is recommended when architectural scope is missing, not mandatory for every task.

### Design a feature or change

Use for a first capability, a new feature, or a change to existing behavior. The example below adds access management; the same workflow applies to other capabilities.

```text
/witboost-tech-adapter Design support for updateAcl in this adapter.
First identify the current access model, then ask me about unresolved
principal mapping, managed permissions, and grant removal behavior.
```

**What you get:** a feature design covering desired behavior, compatibility, ownership, open questions, and test impact. Accepted architectural decisions update `docs/HLD.md` and the append-only `docs/decisions/DECISIONS.md`.

### Implement an agreed change

Use when the intended behavior is already defined, whether the adapter is new or existing.

```text
/witboost-tech-adapter Implement the agreed updateAcl design.
Keep the patch focused and run the relevant local tests.
Do not run checks against a live environment.
```

**What you get:** a focused patch, validation results, and explicit gaps that still require target-environment verification.

Implementation follows the agreed design; it does not require repeating assessment or high-level design when the relevant context is already available.

### Validate existing behavior

Use to check an implementation, independently of whether the agent wrote it.

```text
/witboost-tech-adapter Validate this adapter's provisioning and teardown
behavior using the relevant local tests. Report the observed results,
coverage gaps, and anything that still needs target-environment verification.
Do not run checks against a live environment.
```

**What you get:** reproducible checks, observed results, and explicit verification gaps. For live validation, name the target environment and authorize any side-effecting checks.

### Review an adapter or change

Use for a scoped review of existing behavior or before opening a PR.

```text
/witboost-tech-adapter Review this change against the adapter contract
and accepted decisions. Report defects, missing tests, and compatibility
risks without changing files.
```

**What you get:** findings ordered by severity, missing decisions, missing tests, and compatibility risks. Review is read-only; request fixes separately, then review again.

## Work on a template

Open the repository containing your templates and invoke `witboost-template`. Provide existing templates and the adapter contract when available so the skill can reuse your conventions.

**Create a template:**

```text
/witboost-template Create an output port template for our tech adapter.
Read the existing templates and adapter contract at the paths I provide.
Ask me about missing requirements before generating files.
Include an edit template.
```

**What you get:** template files and skeleton content based on the confirmed component type, Git provider, descriptor contract, and environment-specific parameters.

**Change an existing field:**

```text
/witboost-template Add a retentionDays field to this template and its
edit template. Check how it reaches the generated descriptor and ask
whether it varies by environment. Do not regenerate the whole template.
```

The skill also supports Blueprints that bundle existing project and component templates into a use case. It previews the Blueprint before creation.

Template workflows run through the skill. The workspace CLI does not currently have a template or policy creation command.

## Where work is saved

Implementations and decisions belong to each asset's repository, not to the toolkit or the workspace root.

For tech adapters, the main artifacts are:

| Artifact | Purpose |
| --- | --- |
| `docs/scaffold-provenance.json` | Records the source and immutable commit used to create the repository. |
| `docs/assessment/ASSESSMENT.md` | Holds the current scoped assessment of existing behavior. |
| `docs/HLD.md` | Describes accepted architecture and lifecycle scope. |
| `docs/decisions/DECISIONS.md` | Preserves accepted decisions without rewriting earlier entries. |
| `docs/reference-descriptors/<kind>.yaml` | Holds a confirmed, realistic internal descriptor for each supported component kind. |

Assessment does not silently change the design or implementation. Proposed decisions stay separate from accepted ones.

## Tips

- Name the target repository and desired outcome in your prompt.
- Supply existing templates, descriptors, and version-specific API documentation instead of asking the agent to guess.
- Resolve behavioral questions before implementation, especially ownership, access removal, retries, and teardown.
- State whether validation should be local-only or may use a named live environment.

## How the toolkit is organized

- [`skills/`](skills/) contains the distributable instructions, references, and examples.
- [`src/`](src/) contains the separate workspace CLI, not AI instructions.
- [`core/`](core/) defines the shared authoring contract; installed skills do not depend on it at runtime.
- [`.github/agents/`](.github/agents/) contains optional thin Copilot wrappers around individual skills.

Each domain skill covers its own workflows. You do not need a separate agent for every lifecycle phase or a separate standards-loading command.

## Development and releases

```bash
npm ci
make validate
```

CLI and skills currently share one synchronized `0.x` release train. Use matching immutable `vX.Y.Z` tags for reproducible installations; breaking changes before `1.0.0` increment the minor version.

See [Contributing](CONTRIBUTING.md) for validation and release rules, and [GitHub Releases](https://github.com/agile-lab-dev/witboost-platform-ai-toolkit/releases) for release notes.
