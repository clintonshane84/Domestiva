# AIDLC Framework Template

This repository contains the **AI Development Life Cycle (AIDLC)** framework that provides a structured, adaptive workflow for AI-assisted software development. This is designed to be added as a submodule to greenfield or brownfield projects that want to adopt the AIDLC framework.

## What is AIDLC?

The AI Development Life Cycle is a comprehensive, adaptive methodology for building software with AI assistance. It provides:

- **Inception Phase** — Planning, requirements gathering, and architectural decisions
- **Construction Phase** — Detailed design, NFR implementation, and code generation  
- **Operations Phase** — Deployment and monitoring workflows (framework for future expansion)

The framework intelligently adapts to your project's needs:
- **Greenfield projects** — Full inception → construction workflow
- **Brownfield projects** — Reverse engineering → inception → construction workflow
- **Adaptive depth** — Simple changes skip unnecessary phases; complex changes get full rigor

## Repository Structure

```
.
├── CLAUDE.md                    # AIDLC workflow rules (override for IDEs/AI tools)
├── AI-DLC.md                    # Framework documentation and architecture
├── aidlc-docs/                  # Template documentation structure
│   ├── inception/               # Inception phase documentation
│   ├── construction/            # Construction phase documentation
│   └── operations/              # Operations phase documentation
└── .aidlc-rule-details/         # Detailed rule files for each workflow stage
    ├── common/                  # Common rules used across all phases
    ├── inception/               # Inception phase rule details
    ├── construction/            # Construction phase rule details
    └── operations/              # Operations phase rule details
```

## Adding to Your Project as a Submodule

### Step 1: Add the submodule

```bash
git submodule add https://github.com/your-org/aidlc-template.git .aidlc
```

This adds the AIDLC framework as a submodule at `.aidlc/` in your project.

### Step 2: Update your project's CLAUDE.md

In your project's root `CLAUDE.md`, modify the rule details loading section to point to the submodule:

```markdown
## MANDATORY: Rule Details Loading
**CRITICAL**: When performing any phase, you MUST read and use relevant content from rule detail files. Check these paths in order and use the first one that exists, regardless of which IDE or setup method was used:
- `.aidlc/aidlc-rule-details/` (AI-DLC Framework submodule)
- `.aidlc/aidlc-rules/aws-aidlc-rule-details/` (typical with AI-assisted setup)
- `.aidlc-rule-details/` (typical with Cursor, Cline, Claude Code, GitHub Copilot)
- `.kiro/aws-aidlc-rule-details/` (typical with Kiro IDE and CLI)
- `.amazonq/aws-aidlc-rule-details/` (typical with Amazon Q Developer)

All subsequent rule detail file references (e.g., `common/process-overview.md`, `inception/workspace-detection.md`) are relative to whichever rule details directory was resolved above.
```

**Alternative:** If you prefer to reference the submodule's CLAUDE.md directly, add this to your project root's `CLAUDE.md`:

```markdown
# PRIORITY: This workflow OVERRIDES all other built-in workflows
# Note: This project uses the AIDLC framework defined in `.aidlc/CLAUDE.md`

[Your custom project-specific rules here...]

[Then include the core workflow from `.aidlc/CLAUDE.md`]
```

### Step 3: Verify the submodule works

Initialize the submodule after cloning:

```bash
git submodule update --init --recursive
```

Then verify your AI tool (Claude Code, Cursor, Cline, etc.) can access the CLAUDE.md and rule details files:

```bash
ls -la .aidlc/CLAUDE.md
ls -la .aidlc/.aidlc-rule-details/
```

## Using AIDLC in Your Project

Once added as a submodule, your AI tool will automatically use the AIDLC workflow defined in `.aidlc/CLAUDE.md` when you request software development tasks.

### Typical Workflow

1. **Describe your change** — Tell the AI what you want to build or fix
2. **Workspace Detection** — The framework analyzes your project structure
3. **Adaptive Phase Execution** — Only needed phases run:
   - **Inception** — Requirements, user stories, and design planning
   - **Construction** — Detailed design, code generation, and testing
   - **Operations** — Deployment and monitoring (when available)
4. **Generated Artifacts** — The framework creates documentation in `aidlc-docs/` to track progress
5. **Code Generation** — Implementation happens alongside documentation

### Project Structure After AIDLC Usage

```
your-project/
├── .aidlc/                  # AIDLC Framework submodule
├── aidlc-docs/              # Generated documentation from workflow
│   ├── inception/           # Requirements, stories, design planning
│   ├── construction/        # Implementation details and decisions
│   └── operations/          # Deployment and monitoring plans
├── CLAUDE.md                # Your project's AI workflow configuration
├── src/                     # Your application code
└── [other project files]
```

## Framework Documentation

- **[CLAUDE.md](./CLAUDE.md)** — Complete AI workflow rules (primary reference for AI tools)
- **[AI-DLC.md](./AI-DLC.md)** — Framework architecture and design philosophy
- **[.aidlc-rule-details/](./aidlc-rule-details/)** — Detailed implementation rules for each workflow phase

## Extensions and Customization

The AIDLC framework supports extensions for:
- **Security** — Security baseline and compliance checks
- **Compliance** — Industry-specific compliance requirements
- **Performance** — Performance optimization patterns
- **Custom** — Project-specific rules and patterns

Extensions are configured in your project's `aidlc-docs/aidlc-state.md` file.

## Key Principles

- **Adaptive Execution** — Only execute stages that add value
- **Transparent Planning** — Always show execution plan before starting
- **User Control** — You can request stage inclusion/exclusion at any time
- **Complete Audit Trail** — All planning decisions and approvals are logged
- **Quality Focus** — Complex changes get full rigor; simple changes stay efficient
- **No Emergent Behavior** — Workflow follows defined patterns, no surprises

## Getting Started

### For New Projects (Greenfield)

1. Add this submodule to your new project
2. Point your CLAUDE.md to `.aidlc/CLAUDE.md`
3. Start by describing your MVP or first feature
4. Follow the AI's guidance through Inception and Construction phases

### For Existing Projects (Brownfield)

1. Add this submodule to your existing project
2. Point your CLAUDE.md to `.aidlc/CLAUDE.md`
3. Ask the AI to analyze your existing codebase
4. Let it reverse-engineer your architecture
5. Then proceed with new changes using the AIDLC workflow

## Support and Contributing

For questions about the AIDLC framework or to contribute improvements:
- Review the detailed rule files in `.aidlc-rule-details/`
- Check the audit trail in `aidlc-docs/audit.md` from your projects
- Follow the patterns established in other AIDLC projects

## License

This framework is provided as a template for AIDLC-guided development. See LICENSE file for details.
