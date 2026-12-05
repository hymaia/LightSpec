<p align="center">
  <a href="https://github.com/augmenter-dev/lightspec">
    <picture>
      <img src="assets/lightspec-logo.svg" alt="LightSpec logo" height="156">
    </picture>
  </a>
  
</p>
<p align="center">Light spec-driven development for AI coding assistants.</p>
<p align="center">
  <a href="https://github.com/augmenter-dev/lightspec/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/augmenter-dev/lightspec/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://www.npmjs.com/package/lightspec"><img alt="npm version" src="https://img.shields.io/npm/v/lightspec?style=flat-square" /></a>
  <a href="https://nodejs.org/"><img alt="node version" src="https://img.shields.io/node/v/lightspec?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" /></a>
  <a href="https://conventionalcommits.org"><img alt="Conventional Commits" src="https://img.shields.io/badge/Conventional%20Commits-1.0.0-yellow.svg?style=flat-square" /></a>
  <a href="https://discord.gg/YctCnvvshC"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white&style=flat-square" /></a>
</p>

<p align="center">
  <img src="assets/openspec_dashboard.png" alt="LightSpec dashboard preview" width="90%">
</p>

# LightSpec

A fork of [OpenSpec](https://github.com/Fission-AI/OpenSpec), focused on simplicity and skill-based agents.

LightSpec aligns humans and AI coding assistants with spec-driven development so you agree on what to build before any code is written. **No API keys required.**

## Why LightSpec?

AI coding assistants are powerful but unpredictable when requirements live in chat history. LightSpec adds a lightweight specification workflow that locks intent before implementation, giving you structured, reviewable outputs.

Key outcomes:
- Human and AI stakeholders agree on specs before work begins.
- Structured change folders (proposals, tasks, and spec updates) keep scope explicit and auditable.
- Shared visibility into what's proposed, active, or archived.
- Works with the AI tools you already use via [agent skills](https://agentskills.io/).

## How LightSpec compares (at a glance)

- **Lightweight**: simple workflow, no API keys, minimal setup.
- **Brownfield-first**: works great beyond 0→1. LightSpec separates the source of truth from proposals: `lightspec/specs/` (current truth) and `lightspec/changes/` (proposed updates). This keeps diffs explicit and manageable across features.
- **Change tracking**: proposals, tasks, and spec deltas live together; archiving merges the approved updates back into specs.
- **Compared to OpenSpec**: LightSpec is a streamlined alternative to OpenSpec, focused on simplicity and ease of adoption. It has fewer commands and a more opinionated workflow, which can reduce cognitive overhead for teams new to spec-driven development.
- **Compared to spec-kit & Kiro**: those shine for brand-new features (0→1). LightSpec also excels when modifying existing behavior (1→n), especially when updates span multiple specs.

See the full comparison in [How LightSpec Compares](#how-lightspec-compares).

## How It Works

```
┌────────────────────┐
│ Draft Change       │
│ Proposal           │
└────────┬───────────┘
         │ share intent with your AI
         ▼
┌────────────────────┐
│ Review & Align     │
│ (edit specs/tasks) │◀──── feedback loop ──────┐
└────────┬───────────┘                          │
         │ approved plan                        │
         ▼                                      │
┌────────────────────┐                          │
│ Implement Tasks    │──────────────────────────┘
│ (AI writes code)   │
└────────┬───────────┘
         │ ship the change
         ▼
┌────────────────────┐
│ Archive & Update   │
│ Specs (source)     │
└────────────────────┘
```

1. Draft a change proposal that captures the spec updates you want.
2. Review the proposal with your AI assistant until everyone agrees.
3. Implement tasks that reference the agreed specs.
4. Archive the change to merge the approved updates back into the source-of-truth specs.

## Getting Started

### Supported AI Tools

- AdaL
- Amazon Q Developer
- Augment
- Claude Code
- Cline
- CodeBuddy
- Command Code
- Continue
- CoStrict
- Cortex Code
- Crush
- Droid
- iFlow CLI
- Junie
- Kilo Code
- Kiro CLI
- Kode
- MCPJam
- Mistral Vibe
- Mux
- Neovate
- OpenClaw
- OpenHands
- Pochi
- Pi
- Qoder
- Qwen Code
- Roo Code
- Trae
- Trae CN
- Universal agent skills (`.agents/skills` in the project, `~/.config/agents/skills` at home; for Codex, Amp, VS Code, Zed, Warp, Goose, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Replit, and similar assistants)
- Windsurf
- Zencoder
- Any AGENTS.md-compatible assistant (via Universal `AGENTS.md`)

### Install & Initialize

#### Prerequisites
- **Node.js >= 20.19.0** - Check your version with `node --version`

#### Step 1: Install the CLI globally

```bash
npm install -g lightspec@latest
```

Verify installation:
```bash
lightspec --version
```

#### Step 2: Initialize LightSpec in your project

Navigate to your project directory:
```bash
cd my-project
```

Run the initialization:
```bash
lightspec init
```

**What happens during initialization:**
- You pick the AI tools to configure (provider IDs such as `claude-code`, `cline`, `costrict`, `qoder`, `qwen-code`, `roo`, `universal`), then choose whether skills go in the project or in your home directory
- LightSpec installs the [agent skills](#agent-skills) for each tool you chose and always writes a managed `AGENTS.md` hand-off at the project root
- It creates the `lightspec/` directory: `lightspec/AGENTS.md` (workflow instructions for your assistant), `lightspec/specs/`, `lightspec/changes/` and `lightspec/changes/archive/`

To skip the prompts (for example in scripts or CI):
```bash
lightspec init --tools claude-code,universal --skills-location project
```
`--tools` also accepts `all` or `none`. Run `lightspec init --help` for the full list of tool IDs.

**After setup:**
- Run `lightspec list` to verify the setup and view any active changes
- If your coding assistant doesn't surface the new skills right away, restart it. Skills are loaded at startup, so a fresh launch ensures they appear
- The skills are named `lightspec-proposal`, `lightspec-apply`, `lightspec-archive`, `lightspec-agentsmd-check` and `lightspec-loop`. How you invoke them depends on your assistant: type `/lightspec-proposal` in Claude Code or mention `$lightspec-proposal` in Codex CLI. You can also ask for a LightSpec proposal in plain language; assistants that select skills automatically will load the matching one

### Optional: Populate Project Context

After `lightspec init` completes, you'll receive a suggested command to validate and populate your project context:

```text
1. Validate and populate your project context:
   Run the "lightspec-agentsmd-check" skill
```

Use the `lightspec-agentsmd-check` skill to check that the root agent instruction file already loaded by your assistant (`AGENTS.md` or `CLAUDE.md`) contains adequate project context. The skill checks for sections like Purpose, Domain Context, Tech Stack, project conventions (Architecture Patterns, Testing Strategy and so on, where relevant) and Important Constraints. If anything is missing, it can help you explore the codebase and fill it in.

### Create Your First Change

Here's a real example showing the complete LightSpec workflow. This works with any AI tool.

#### 1. Draft the Proposal
Start by asking your AI to create a change proposal:

```text
You: Create a LightSpec change proposal for adding profile search filters by role and team
     (Shortcut: /lightspec-proposal Add profile search filters)

AI:  I'll create a LightSpec change proposal for profile filters.
     *Scaffolds lightspec/changes/add-profile-filters/ with proposal.md, tasks.md, spec deltas.*
```

#### 2. Verify & Review
Check that the change was created correctly and review the proposal:

```bash
$ lightspec list                             # Confirm the change folder exists
$ lightspec validate add-profile-filters     # Validate spec formatting
$ lightspec show add-profile-filters         # Review the proposal
```

Read `tasks.md` and the spec deltas under `lightspec/changes/add-profile-filters/specs/` directly, or use `lightspec show add-profile-filters --json --deltas-only` to see the parsed deltas.

#### 3. Refine the Specs
Iterate on the specifications until they match your needs:

```text
You: Can you add acceptance criteria for the role and team filters?

AI:  I'll update the spec delta with scenarios for role and team filters.
     *Edits lightspec/changes/add-profile-filters/specs/profile/spec.md and tasks.md.*
```

#### 4. Implement the Change
Once specs look good, start implementation:

```text
You: The specs look good. Let's implement this change.
     (Shortcut: /lightspec-apply add-profile-filters)

AI:  I'll work through the tasks in the add-profile-filters change.
     *Implements tasks from lightspec/changes/add-profile-filters/tasks.md*
     *Marks tasks complete: Task 1.1 ✓, Task 1.2 ✓, Task 2.1 ✓...*
```

#### 5. Archive the Completed Change
After implementation is complete, archive the change:

```text
AI:  All tasks are complete. The implementation is ready.

You: Please archive the change
     (Shortcut: /lightspec-archive add-profile-filters)

AI:  I'll archive the add-profile-filters change.
     *Runs: lightspec archive add-profile-filters --yes*
     ✓ Change archived successfully. Specs updated. Ready for the next feature!
```

Or run the command yourself in terminal:
```bash
$ lightspec archive add-profile-filters --yes  # Archive the completed change without prompts
```

## Command Reference

```bash
lightspec init [path] [--tools <ids>] [--skills-location project|home]  # Set up LightSpec and install skills
lightspec update [path]      # Refresh AGENTS.md and the skills of already-configured tools
lightspec list [--specs]     # List active changes (or specs)
lightspec view               # Dashboard of specs and changes
lightspec show <item>        # Show a change (its proposal) or a spec; --json for structured output
lightspec validate <item>    # Check change or spec formatting (--strict, --all, --json)
lightspec archive <change> [--yes|-y]   # Apply the change's deltas to lightspec/specs/ and move it to
                                        # lightspec/changes/archive/YYYY-MM-DD-<change>/
```

Also available: `lightspec config …` (global settings), `lightspec completion …` (shell completions) and `lightspec feedback <message>`. The older `lightspec change …` and `lightspec spec …` command groups still work but are deprecated in favour of the commands above. Run `lightspec --help` or `lightspec <command> --help` for every option.

## Example: How AI Creates LightSpec Files

When you ask your AI assistant to "add two-factor authentication", it creates:

```
lightspec/
├── specs/
│   └── auth/
│       └── spec.md           # Existing auth spec (current truth)
└── changes/
    └── add-2fa/              # Scaffolded by the lightspec-proposal skill
        ├── proposal.md       # Why and what changes
        ├── tasks.md          # Implementation checklist
        ├── design.md         # Technical decisions (optional)
        └── specs/
            └── auth/
                └── spec.md   # Delta: added and modified requirements
```

### Existing Spec (`lightspec/specs/auth/spec.md`):

```markdown
# Auth Specification

## Purpose
Authentication and session management for users signing in to the application.

## Requirements
### Requirement: User Authentication
The system SHALL issue a JWT on successful login.

#### Scenario: Valid credentials
- WHEN a user submits valid credentials
- THEN a JWT is returned
```

### AI-Generated Change Delta (created in `lightspec/changes/add-2fa/specs/auth/spec.md`):

```markdown
# Delta for Auth

## ADDED Requirements
### Requirement: Two-Factor Authentication
The system MUST require a second factor during login.

#### Scenario: OTP required
- WHEN a user submits valid credentials
- THEN an OTP challenge is required

## MODIFIED Requirements
### Requirement: User Authentication
The system SHALL issue a JWT only after the second factor has been verified.

#### Scenario: Valid credentials and OTP
- WHEN a user submits valid credentials and a valid OTP
- THEN a JWT is returned
```

### AI-Generated Tasks (created in `lightspec/changes/add-2fa/tasks.md`):

```markdown
## 1. Database Setup
- [ ] 1.1 Add OTP secret column to users table
- [ ] 1.2 Create OTP verification logs table

## 2. Backend Implementation  
- [ ] 2.1 Add OTP generation endpoint
- [ ] 2.2 Modify login flow to require OTP
- [ ] 2.3 Add OTP verification endpoint

## 3. Frontend Updates
- [ ] 3.1 Create OTP input component
- [ ] 3.2 Update login flow UI
```

**Note:** You usually don't write these files by hand: your AI assistant generates them from your requirements and the existing codebase. You can still create or edit them manually.

## Understanding LightSpec Files

### Delta Format

Deltas are "patches" that show how specs change:

- **`## ADDED Requirements`** - New capabilities
- **`## MODIFIED Requirements`** - Changed behavior (include complete updated text)
- **`## REMOVED Requirements`** - Deprecated features (the requirement header alone is enough)
- **`## RENAMED Requirements`** - Renamed requirements, as `FROM`/`TO` pairs:
  ```markdown
  ## RENAMED Requirements
  - FROM: `### Requirement: Login`
  - TO: `### Requirement: User Authentication`
  ```

**Format requirements:**
- Use `### Requirement: <name>` for headers
- Every ADDED or MODIFIED requirement needs at least one `#### Scenario:` block
- Use SHALL/MUST in ADDED and MODIFIED requirement text
- Run `lightspec validate <change> --strict` to check a change before review

## How LightSpec Compares

### vs. OpenSpec
OpenSpec has evolved into a more mature yet more complex tool with a rich feature set. LightSpec focuses on simplicity and ease of adoption, especially for teams new to spec-driven development: it installs five skills and keeps the command set small.

### vs. spec-kit
LightSpec’s two-folder model (`lightspec/specs/` for the current truth, `lightspec/changes/` for proposed updates) keeps state and diffs separate, and each change carries explicit ADDED/MODIFIED/REMOVED/RENAMED deltas that are merged into the specs on archive. This scales when you modify existing features or touch several specs in one change.

### vs. Kiro.dev
Kiro keeps requirements, design and tasks per feature under `.kiro/specs/<feature>/`. LightSpec keeps a single current-truth spec per capability in `lightspec/specs/` and puts each change (proposal, tasks, design and the deltas to every affected spec) in one folder under `lightspec/changes/`, so a change that touches several capabilities is still reviewed and archived as one unit.

### vs. No Specs
Without specs, AI coding assistants generate code from vague prompts, often missing requirements or adding unwanted features. LightSpec brings predictability by agreeing on the desired behavior before any code is written.

## Team Adoption

1. **Initialize LightSpec** – Run `lightspec init` in your repo.
2. **Start with new features** – Ask your AI to capture upcoming work as change proposals.
3. **Grow incrementally** – Each change archives into living specs that document your system.
4. **Stay flexible** – Different teammates can use Claude Code, CodeBuddy, Cursor, or any AGENTS.md-compatible tool while sharing the same specs.

When someone adopts a new tool, run `lightspec init --tools <id>` to add its skills. Run `lightspec update` to refresh the instructions and skills of tools that are already configured.

## Updating LightSpec

1. **Upgrade the package**
   ```bash
   npm install -g lightspec@latest
   ```
2. **Refresh agent instructions**
   - Run `lightspec update` inside each project to refresh `AGENTS.md` and the skills of the tools already configured there. To add a tool, run `lightspec init --tools <id>`.

## Contributing

- Install dependencies: `pnpm install`
- Build: `pnpm run build`
- Test: `pnpm test`
- Develop CLI locally: `pnpm run dev` or `pnpm run dev:cli`
- Conventional commits (one-line): `type(scope): subject`

<details>
<summary><strong>Maintainers & Advisors</strong></summary>

See [MAINTAINERS.md](MAINTAINERS.md) for the list of core maintainers and advisors who help guide the project.

</details>

## Agent Skills

`lightspec init` installs five skills for every tool you configure:

- `lightspec-agentsmd-check` - Check the completeness of AGENTS.md or CLAUDE.md
- `lightspec-proposal` - Create a new change
- `lightspec-apply` - Implement an approved change and keep its tasks in sync
- `lightspec-archive` - Archive a completed change and update the specs
- `lightspec-loop` - Implement several active changes one after another, each in a fresh subagent

## License

MIT
