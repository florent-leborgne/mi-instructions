# Elastic Documentation Instructions for AI Agents

This directory contains comprehensive instructions for AI agents authoring and maintaining Elastic documentation. The instructions are organized in a three-tier hierarchy for easy navigation.

## Quick Start

1. **Start here**: Read `1-core/AGENTS.md` for core principles and overview
2. **Follow workflows**: Consult `1-core/writing-workflow.instructions.md` for step-by-step processes
3. **Reference as needed**: Use files in `2-syntax/` for technical details and `3-tasks/` for specific tasks

## Directory Structure

```
.github/instructions/
├── README.md (this file)
│
├── 1-core/              # Start here - Core concepts and workflows
│   ├── AGENTS.md
│   └── writing-workflow.instructions.md
│
├── 2-syntax/            # Reference materials - Syntax and mechanisms
│   ├── applies-to.instructions.md
│   ├── frontmatter-structure.instructions.md
│   ├── markdown-syntax.instructions.md
│   ├── style-guide.instructions.md
│   └── substitutions.instructions.md
│
└── 3-tasks/             # Task-specific guides
    ├── documentation-structure.instructions.md
    ├── frontmatter-audit.instructions.md
    ├── frontmatter-description.instructions.md
    ├── page-opening.instructions.md
    └── technical-summaries.instructions.md
```

## Tier 1: Core (Start Here)

### `1-core/AGENTS.md`
**Purpose**: Main overview and entry point
- Core principles (cumulative docs, voice & tone, accessibility)
- High-level overview of key mechanisms
- Quick reference to all other instruction files
- Quality checklist

**When to use**: Start of every session, when you need orientation

### `1-core/writing-workflow.instructions.md`
**Purpose**: Step-by-step workflows for common tasks
- Creating new documentation pages
- Updating existing pages
- Writing page openings
- Auditing frontmatter
- Handling file renames/moves
- Linting best practices

**When to use**: When you need a process to follow for a specific task

## Tier 2: Syntax References

### `2-syntax/substitutions.instructions.md`
**Purpose**: Complete guide to Jinja2 substitutions
- Why use substitutions
- Naming patterns (namespaced vs direct)
- Complete list of common substitutes
- Usage in text and code blocks
- How to find all available substitutes

**When to use**: 
- Writing any documentation content
- When linting reports missing substitutions
- When unsure which substitute to use

### `2-syntax/applies-to.instructions.md`
**Purpose**: Complete guide to the `applies_to` mechanism
- Core concept of cumulative documentation
- Three levels (page, section, inline)
- Syntax and valid values
- Guidelines by product type
- Complex version scenarios
- Badge placement rules

**When to use**:
- Adding frontmatter to new pages
- Tagging version-specific content
- When feature availability changes
- When functionality is deprecated/removed

### `2-syntax/frontmatter-structure.instructions.md`
**Purpose**: Complete guide to page frontmatter
- Required elements (applies_to, products, description)
- Optional elements (navigation_title)
- Complete examples
- Common mistakes to avoid

**When to use**:
- Creating new pages
- Auditing frontmatter
- When linting reports frontmatter errors

### `2-syntax/markdown-syntax.instructions.md`
**Purpose**: Markdown syntax and special components
- Comments (% syntax)
- Headings with anchors
- Emphasis (bold, italic, monospace)
- Lists and tables
- Code blocks
- Dropdowns and tabs
- Admonitions
- Links (internal and external)

**When to use**:
- Formatting documentation content
- Adding special components
- Creating navigation structures
- When unsure of syntax

### `2-syntax/style-guide.instructions.md`
**Purpose**: Writing style, grammar, and accessibility
- Voice and tone guidelines
- Accessibility requirements (alt text, meaningful links, plain language)
- Grammar rules (American English, present tense, Oxford comma)
- Vale linting compliance
- SEO guidelines
- Forbidden terms

**When to use**:
- Writing any content
- When linting reports style violations
- When unsure about terminology
- For SEO optimization

## Tier 3: Task-Specific Guides

### `3-tasks/documentation-structure.instructions.md`
**Purpose**: Four content types and how to organize them
- Tutorials (learning-oriented)
- How-To Guides (goal-oriented)
- Reference (information-oriented)
- Explanation (understanding-oriented)
- When to use each type
- Structure for each type
- Page scope guidelines
- Organizing page sequences

**When to use**:
- Creating new documentation
- Auditing existing documentation
- Restructuring large pages
- Organizing sections in TOC

### `3-tasks/page-opening.instructions.md`
**Purpose**: Optimizing the first 10 lines after frontmatter
- Classifying documentation type
- H1 title requirements
- Opening paragraph patterns by doc type
- Requirements section
- Using substitutions in openings
- Linting workflow

**When to use**:
- Creating new pages
- Improving page discoverability
- SEO optimization
- When linting reports errors in page openings

### `3-tasks/frontmatter-description.instructions.md`
**Purpose**: Writing meta descriptions for SEO
- Requirements (length, format, style)
- Pattern examples by doc type
- What to avoid
- Plain text requirement (no substitutions)

**When to use**:
- Writing descriptions for new pages
- Improving existing descriptions
- SEO optimization

### `3-tasks/frontmatter-audit.instructions.md`
**Purpose**: Auditing frontmatter completeness
- Configuration per documentation area
- Required elements checklist
- Execution instructions
- Templates

**When to use**:
- Auditing multiple files
- Ensuring consistency across a documentation area
- Validating frontmatter compliance

### `3-tasks/technical-summaries.instructions.md`
**Purpose**: Technical summaries for How-To guides (future use)
- When to include
- What to include
- Format and placement
- Examples

**Status**: Reserved for future implementation. Not currently referenced by other files.

## Cross-Reference Notation

Throughout the instruction files, you'll see cross-references using the `@` symbol:

```markdown
**See** `@2-syntax/substitutions.instructions.md` for complete list.
```

This notation indicates:
- `@` = reference to another instruction file
- `directory/filename` = location within the instructions folder

## Common Workflows

### I'm creating a new page

1. Read `@1-core/writing-workflow.instructions.md` → "Workflow 1: Creating a New Documentation Page"
2. Reference `@3-tasks/documentation-structure.instructions.md` to determine doc type
3. Reference `@2-syntax/frontmatter-structure.instructions.md` for frontmatter
4. Reference `@3-tasks/page-opening.instructions.md` for opening
5. Reference `@2-syntax/substitutions.instructions.md` and `@2-syntax/style-guide.instructions.md` while writing

### I'm updating an existing page

1. Read `@1-core/writing-workflow.instructions.md` → "Workflow 2: Updating an Existing Page"
2. Reference `@2-syntax/applies-to.instructions.md` if functionality changed
3. Reference `@2-syntax/substitutions.instructions.md` and `@2-syntax/style-guide.instructions.md` while editing

### I'm optimizing page openings

1. Read `@1-core/writing-workflow.instructions.md` → "Workflow 3: Writing Page Openings"
2. Reference `@3-tasks/page-opening.instructions.md` for detailed guidance
3. Reference `@2-syntax/substitutions.instructions.md` for product names
4. Reference `@2-syntax/style-guide.instructions.md` for Vale compliance

### I'm auditing frontmatter

1. Read `@1-core/writing-workflow.instructions.md` → "Workflow 4: Auditing Frontmatter"
2. Reference `@3-tasks/frontmatter-audit.instructions.md` for checklist
3. Reference `@2-syntax/frontmatter-structure.instructions.md` for requirements
4. Reference `@3-tasks/frontmatter-description.instructions.md` for descriptions

### I have a linting error

1. Read the error message
2. For "Use substitute..." errors → `@2-syntax/substitutions.instructions.md`
3. For Vale style errors → `@2-syntax/style-guide.instructions.md`
4. For frontmatter errors → `@2-syntax/frontmatter-structure.instructions.md`
5. For applies_to errors → `@2-syntax/applies-to.instructions.md`

## Key Principles to Remember

1. **Cumulative documentation**: Content for all versions co-exists in the same files, controlled by `applies_to` tags
2. **Always use substitutions**: Never hardcode product names or features
3. **Accessibility is non-negotiable**: Descriptive links, alt text, plain language
4. **Run linting immediately**: After every change, fix ALL errors
5. **Follow Vale rules**: American English, present tense, active voice, forbidden terms
6. **Document your changes**: Add comments with agent name and date

## What to Do When Uncertain

- **Version information**: Ask the user
- **Feature availability**: Ask the user  
- **Product-specific details**: Check similar existing documentation, then ask
- **Style questions**: Consult `@2-syntax/style-guide.instructions.md`
- **Syntax questions**: Consult relevant files in `2-syntax/`
- **Structure questions**: Consult `@3-tasks/documentation-structure.instructions.md`

## File Status

### Active Files (Use These)
All files in `1-core/`, `2-syntax/`, and `3-tasks/` directories are active and should be used.

### Archived Files (Do Not Use)
- `AGENTS.md.old` - Replaced by `1-core/AGENTS.md`
- `frontmatter-appliesto.instructions.md.old` - Replaced by `2-syntax/applies-to.instructions.md`

### Reserved Files (Future Use)
- `3-tasks/technical-summaries.instructions.md` - Not yet implemented, not referenced

## Updates and Maintenance

When instruction files are updated:
1. Cross-references remain valid (files don't move once in structure)
2. Check related files for consistency
3. Update this README if structure changes
4. Preserve archived files for reference

## Questions or Issues

If instructions conflict or are unclear:
1. Refer to `1-core/AGENTS.md` for core principles
2. The most specific instruction takes precedence
3. When in doubt, ask the user

---

**Last updated**: 2024-11-25
**Structure version**: 1.0


