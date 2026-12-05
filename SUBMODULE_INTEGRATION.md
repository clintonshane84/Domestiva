# Integrating AIDLC Framework as a Submodule

This document provides detailed instructions for adding the AIDLC framework to your project as a submodule.

## Quick Start

### 1. Add the Submodule

```bash
git submodule add https://github.com/your-org/aidlc-template.git .aidlc
git commit -m "chore: Add AIDLC framework as submodule"
```

### 2. Update Your Project's CLAUDE.md

Your project's root `CLAUDE.md` should reference the submodule's rule details:

**Minimal Integration (Option A):**

Replace the rule details loading section with:

```markdown
# PRIORITY: This workflow OVERRIDES all other built-in workflows
# When user requests software development, ALWAYS follow this workflow FIRST

## MANDATORY: Rule Details Loading
**CRITICAL**: When performing any phase, you MUST read and use relevant content from rule detail files. Check these paths in order and use the first one that exists:
- `.aidlc/.aidlc-rule-details/` (AIDLC Framework submodule - PRIMARY)
- `.aidlc-rule-details/` (Custom project rules override - if you add this)
- `.kiro/aws-aidlc-rule-details/`
- `.amazonq/aws-aidlc-rule-details/`

All subsequent rule detail file references are relative to whichever rule details directory was resolved above.
```

Then include the rest of the workflow from `.aidlc/CLAUDE.md`.

**Full Integration (Option B):**

Keep your project's CLAUDE.md minimal and reference the submodule's:

```markdown
# PRIORITY: This workflow OVERRIDES all other built-in workflows
# Note: This project uses the AIDLC framework

## Loading AIDLC Framework
The complete adaptive workflow is defined in `.aidlc/CLAUDE.md`. 
This submodule is loaded first for all rule details and workflow logic.

---

[Include the full content from .aidlc/CLAUDE.md here, or reference it directly]
```

### 3. Verify the Integration

After adding the submodule, verify it's properly set up:

```bash
# Initialize submodule if needed
git submodule update --init --recursive

# Verify files are accessible
test -f .aidlc/CLAUDE.md && echo "✓ CLAUDE.md found"
test -d .aidlc/.aidlc-rule-details && echo "✓ Rule details found"
test -d .aidlc/aidlc-docs && echo "✓ Documentation structure found"
```

## Project Structure After Integration

```
your-project/
├── .aidlc/                          # AIDLC Framework submodule
│   ├── CLAUDE.md                    # Core workflow (reference)
│   ├── AI-DLC.md                    # Framework documentation
│   ├── aidlc-docs/                  # Template docs
│   └── .aidlc-rule-details/         # Rule details (PRIMARY)
│
├── .aidlc-rule-details/             # [OPTIONAL] Custom project rules
│   ├── custom-rules.md              # Your project-specific rules
│   └── ...
│
├── aidlc-docs/                      # Generated during workflow execution
│   ├── inception/
│   ├── construction/
│   ├── operations/
│   ├── aidlc-state.md
│   └── audit.md
│
├── CLAUDE.md                        # Your project's AI configuration
├── README.md                        # Your project's main documentation
└── [your project files]
```

## Configuration Options

### Option 1: Reference Submodule Only

Use this when you want no project-specific customization:

```markdown
## MANDATORY: Rule Details Loading
Check these paths in order:
- `.aidlc/.aidlc-rule-details/` (PRIMARY - AIDLC Framework)
- `.amazonq/aws-aidlc-rule-details/`
- `.kiro/aws-aidlc-rule-details/`
```

### Option 2: Add Project-Specific Customization

Create a `.aidlc-rule-details/` directory in your project root to add custom rules:

```bash
mkdir -p .aidlc-rule-details
# Add your custom rule files here
```

Update your CLAUDE.md to check project rules first:

```markdown
## MANDATORY: Rule Details Loading
Check these paths in order:
- `.aidlc-rule-details/` (Project-specific overrides)
- `.aidlc/.aidlc-rule-details/` (AIDLC Framework base)
- `.amazonq/aws-aidlc-rule-details/`
```

### Option 3: Extend AIDLC with Extensions

The AIDLC framework supports extensions. Create an `extensions/` directory in `.aidlc-rule-details/`:

```bash
mkdir -p .aidlc-rule-details/extensions/your-extension
```

Extensions are opt-in and loaded during Requirements Analysis. See CLAUDE.md for details.

## Common Integration Patterns

### Pattern 1: Greenfield Project

For new projects starting fresh with AIDLC:

1. Add `.aidlc` submodule
2. Set up minimal CLAUDE.md pointing to submodule
3. Start with a new feature request
4. Follow the Inception → Construction workflow

### Pattern 2: Brownfield Project with Existing Code

For projects with existing codebase:

1. Add `.aidlc` submodule
2. Set up CLAUDE.md pointing to submodule
3. Ask the AI to analyze your existing code
4. It will execute Reverse Engineering → Inception → Construction
5. Generated documentation goes into `aidlc-docs/`

### Pattern 3: Brownfield Project with Existing Documentation

For projects that already have requirements/design docs:

1. Add `.aidlc` submodule
2. Set up CLAUDE.md pointing to submodule
3. Place existing docs in workspace
4. AIDLC will detect them and use as starting point
5. Proceeding through Requirements Analysis and Construction

## Updating the Submodule

When AIDLC framework updates are available:

```bash
cd .aidlc
git pull origin main
cd ..
git add .aidlc
git commit -m "chore: Update AIDLC framework to latest version"
```

Or use the shorthand:

```bash
git submodule update --remote .aidlc
git add .aidlc
git commit -m "chore: Update AIDLC framework"
```

## Troubleshooting

### Submodule Not Cloning

If `.aidlc` is empty after clone:

```bash
git submodule update --init --recursive
```

### CLAUDE.md Not Found

Verify file exists:

```bash
ls -la .aidlc/CLAUDE.md
# Should show the file. If not, run: git submodule update --init
```

### Rule Details Not Loading

Check that AI tool can access the path:

```bash
ls -la .aidlc/.aidlc-rule-details/
# Should show: common/, inception/, construction/, operations/ directories
```

### Changes to CLAUDE.md Not Taking Effect

Clear your AI tool's context:
- For Claude Code: Reload the workspace or restart the terminal
- For Cursor/Cline: Reopen the project
- For Amazon Q: Ask it to re-read the CLAUDE.md file

## Best Practices

1. **Keep CLAUDE.md Minimal** — Reference the submodule, don't duplicate
2. **Don't Modify Submodule Files** — Make changes in your project, not in `.aidlc/`
3. **Commit Submodule Updates** — Always commit when updating the submodule reference
4. **Use Extensions for Customization** — Add project-specific rules via extensions in `.aidlc-rule-details/`
5. **Review Generated Documentation** — Check `aidlc-docs/` to understand the workflow decisions
6. **Track Your Progress** — Monitor `aidlc-docs/aidlc-state.md` and `audit.md` for phase completion

## Example CLAUDE.md for Your Project

Here's a complete example of a project CLAUDE.md that uses this submodule:

```markdown
# PRIORITY: This workflow OVERRIDES all other built-in workflows
# When user requests software development, ALWAYS follow this workflow FIRST

## Project Overview
This project uses the [AIDLC Framework](https://github.com/your-org/aidlc-template) 
for AI-assisted development.

## MANDATORY: Rule Details Loading
**CRITICAL**: When performing any phase, check these paths for rule details:
- `.aidlc/.aidlc-rule-details/` (AIDLC Framework - PRIMARY)
- `.aidlc-rule-details/` (Project-specific customizations - if present)
- `.amazonq/aws-aidlc-rule-details/` (fallback)

## Project-Specific Configuration

### Stack
- **Language**: [Your language]
- **Framework**: [Your framework]
- **Database**: [Your database]
- **Deployment**: [Your deployment target]

### Key Files
- `/src` — Application source code
- `/tests` — Test files
- `/docs` — Project documentation
- `aidlc-docs/` — Generated AIDLC workflow documentation

### Extension Configuration
The following AIDLC extensions are enabled for this project:
- Security baseline checks
- [Add your enabled extensions]

---

## Adaptive Software Development Workflow

[Copy the full workflow from `.aidlc/CLAUDE.md` here, or include by reference]
```

## Support

For issues or questions about integrating AIDLC:
1. Check the main [README.md](./README.md)
2. Review [CLAUDE.md](./CLAUDE.md) for workflow details
3. Consult the rule details in `.aidlc-rule-details/`
4. Check your project's `aidlc-docs/audit.md` for workflow history
