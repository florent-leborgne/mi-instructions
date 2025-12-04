# Page Opening Instructions

Optimize the first 10 lines after frontmatter to maximize discoverability and provide immediate value to readers.

## Overview

The page opening consists of:
1. H1 title with anchor
2. Opening paragraph (2-4 lines) stating purpose and value
3. Requirements section (if not already present within first 50 lines)

**Key principles**:
- Don't repeat the frontmatter description. The opening should provide fresh context and value.
- Don't have two consecutive paragraphs that repeat each other. Each paragraph should add new information or perspective.

## Step 1: Classify the Documentation Type

Before writing the opening, identify the documentation type. This determines the structure and tone.

**Five types:**
- **Tutorial**: Learning-oriented, hands-on for beginners
- **How-To Guide**: Goal-oriented task instructions
- **Reference**: Technical specifications
- **Explanation**: Conceptual overviews
- **Overview**: Parent pages that introduce a feature area (have `children:` in `toc.yml`)

**See** `@3-tasks/documentation-structure.instructions.md` for complete definitions and characteristics.

### Identifying Overview Pages

**Overview pages** are special - they introduce an entire feature or section:
- Listed in `toc.yml` as parent entries with `children:`
- Typically shorter than other page types (1-2 sections)
- Named simply after the feature (e.g., `discover.md`, `dashboards.md`)
- Focus on "what" and "why" rather than "how"

**Example from toc.yml:**
```yaml
- file: discover.md          # ← Overview page
  children:
    - file: discover/discover-get-started.md
    - file: discover/document-explorer.md
```

## Step 2: H1 Title Requirements

### H1 Must Be:

1. **Discoverable**: Use clear, searchable terms
   - Include feature/tool name explicitly
   - Add context: "in [product]", "with [tool]"
   - Good: "Create visualizations in Lens"
   - Bad: "Visualization creation"

2. **Specific and actionable**: Clearly indicate page content
   - Tutorials: "Get started with [feature]"
   - How-to: "Configure [feature]", "Troubleshoot [problem]"
   - Reference: "[Feature] settings", "[API] reference"
   - Explanation: "How [feature] works", "Understanding [concept]"

3. **Unique**: Must be unique across all documentation

4. **Has anchor**: Always include anchor in brackets

**Syntax:**
```markdown
# Configure data views in Kibana [configure-data-views]
```

### Navigation Title

If H1 exceeds ~50 characters, add `navigation_title` to frontmatter:

```yaml
---
navigation_title: "Configure ML alerts"
---
```

**See** `@2-syntax/frontmatter-structure.instructions.md` for frontmatter details.

## Step 3: Opening Paragraph (Lines 2-4)

The opening paragraph immediately follows the H1 and serves multiple purposes:
- **Define** what the feature/tool/capability IS (if relevant to the page)
- **Explain** what it DOES and how it works
- **Communicate** its value and benefits
- **State** the page's purpose and scope

**Critical principle**: Don't sacrifice important definitions and feature explanations for brevity. The opening should help readers understand what they're working with, not just what the page covers.

### For Tutorials

Define what the feature is, explain how it works, and state what the tutorial covers:

```markdown
Elasticsearch Query Language ({{esql}}) makes it easier to explore and analyze your 
{{product.elasticsearch}} data directly in **Discover**. {{esql}} uses a piped syntax 
where you chain commands together to filter, transform, and aggregate data without 
needing to switch between different query interfaces. This tutorial walks you through 
querying sample data with {{esql}}, from basic field selection to complex filtering 
and visualization.
```

**Guidelines:**
- Define what the feature/technology IS
- Explain HOW IT WORKS (key characteristics or approach)
- State what the tutorial COVERS (scope and progression)
- Include valuable context that helps users understand what they'll be working with
- State learning outcomes clearly
- Don't emphasize sample data in the intro (mention in prerequisites)
- Only include time estimates if actually tested
- **Don't duplicate content** from other sections of the page

### For How-To Guides

Define what the feature is, explain what it does, and state how this guide helps:

```markdown
Pattern analysis in **Discover** helps you find patterns in unstructured log messages by 
performing categorization analysis on text fields. It creates categories based on message 
structures, displays their distribution in a chart, and provides example documents for each 
pattern. This makes it easier to identify common log patterns, filter out noise, and focus 
on anomalous messages during troubleshooting.
```

**Guidelines:**
- Define what the feature/capability IS
- Explain WHAT IT DOES and how it works
- State the VALUE/benefits users gain
- Indicate what the guide covers
- Include technical details that help users understand the feature
- Don't sacrifice useful definitions for brevity

### For Reference Documentation

Define the feature, API, or component and state its primary purpose:

```markdown
API keys provide secure, token-based authentication for applications accessing {{product.elasticsearch}}.
Use API keys instead of usernames and passwords when integrating external applications.
You can create, manage, and revoke API keys through the Stack Management UI or the API.
```

**Guidelines:**
- Define what's being documented
- State primary purpose
- Indicate where/how it's used

### For Explanation Documentation

Establish context and state what concepts will be covered:

```markdown
Index lifecycle management automates the management of indices as they age. Understanding 
lifecycle phases, policies, and transitions helps you optimize storage costs and query 
performance for time-series data.
```

**Guidelines:**
- Provide context
- State what concepts are covered
- Explain why it matters

### For Overview Pages

State what the feature is, its primary value, and summarize key capabilities:

```markdown
**Discover** is the primary tool for exploring your data in {{product.kibana}}. 
Search and filter documents, analyze field structures, visualize patterns, and 
save your findings to reuse later or share with dashboards. Whether you're 
investigating issues, analyzing trends, or validating data quality, **Discover** 
provides a flexible interface for understanding what's in your {{product.elasticsearch}} 
indices.
```

**Guidelines:**
- Define the feature clearly (what it is)
- State primary value proposition (why it matters)
- Summarize 3-5 key capabilities in accessible language
- Use scenarios to illustrate use cases ("Whether you're... or...")
- Keep it concise but comprehensive (2-4 sentences)
- **Do NOT** add a Requirements section
- **Do NOT** include procedural details

## Step 4: Requirements Section

Add a dedicated `## Requirements` section (as an H2 heading) **if and only if**:
- There is NOT already an explicit requirements or prerequisites section within the first 50 lines
- **AND the page is NOT an overview page** (see Special Cases below)

**Format:**
```markdown
## Requirements

- Access to {{product.kibana}} with admin privileges
- At least one {{data-source}} configured
- Basic understanding of {{product.elasticsearch}} indices
```

**What to include:**
- System access requirements
- Required permissions
- Prerequisite knowledge
- Data or configuration that must exist before starting
- Software version requirements (ONLY if feature requires version > 9.0)

**What NOT to include:**
- Detailed setup instructions (those belong in the main body)
- Explanatory notes or tips (use the main body or admonitions)
- Procedural steps (e.g., "To enable X, go to settings...")
- Feature comparisons or technical details
- Content duplicated from other sections of the page
- **Version numbers prior to 9.0** (these docs are for Stack 9+)

**Version information:**
- ❌ DON'T: "Access to {{product.kibana}} (version 8.0 or later)"
- ✅ DO: "Access to {{product.kibana}}" (if available since 9.0)
- ✅ DO: "Access to {{product.kibana}} (version 9.1 or later)" (if introduced in 9.1)

**Keep it simple:** Requirements should be a brief checklist, not a mini-tutorial.

**See** `@3-tasks/documentation-structure.instructions.md` for structure requirements by doc type.

### Special Cases for Requirements

#### Overview Pages (No Requirements Section)

**Overview pages** are parent pages in the documentation structure (they have `children:` in `toc.yml`). These pages introduce a feature area and should NOT have a Requirements section.

**Instead, focus on:**
- Feature value proposition
- Key capabilities (3-5 main capabilities)
- Brief guidance on which child pages to visit for specific tasks

**Example:**
```markdown
# Discover [discover]

**Discover** is the primary tool for exploring your data in {{product.kibana}}. 
Search and filter documents, analyze field structures, visualize patterns, and 
save your findings to reuse later or share with dashboards.

Key capabilities include searching with multiple query languages, analyzing field 
statistics, creating visualizations from your data, and saving sessions for reuse.
```

#### Pages with Important/Warning Admonitions

If a page has an `important` or `warning` admonition near the start:
- ✅ Keep the admonition in place (don't move or remove it)
- ✅ You can still add or optimize the Requirements section
- ✅ The admonition can appear before or after the Requirements section

## Step 5: Use Substitutions (CRITICAL)

**ALWAYS use Jinja2 substitutes** for product names, features, and UI elements. This is mandatory.

**Common substitutes:**
- Products: `{{product.kibana}}`, `{{product.elasticsearch}}`
- Deployment types: `{{ece}}`, `{{eck}}`, `{{ech}}`
- Features: `{{esql}}`, `{{data-source}}`, `{{data-sources}}`

### Acronyms on First Use

**CRITICAL**: Spell out acronyms on first occurrence with the substitute in parentheses:

**First occurrence:**
```markdown
Elasticsearch Query Language ({{esql}}) makes it easier to query your data.
```

**Subsequent occurrences:**
```markdown
Use {{esql}} to filter and aggregate results.
```

**Exceptions:** Well-known acronyms (API, URL, HTTP, UI) don't need to be spelled out.

**See** `@2-syntax/substitutions.instructions.md` for the complete list.

### Linting Workflow

**Run linting IMMEDIATELY** after modifying page openings:

1. Modify the opening section (H1 + first 10-15 lines)
2. **IMMEDIATELY run linting** on that file
3. Fix ALL substitute errors and style violations
4. Only then move to the next file

**Scope of fixes**: If you touch the opening section, fix ALL errors in:
- Main opening paragraph
- Any note/warning/tip blocks in the opening
- Lists or bullet points in the opening
- Anything within first ~15 lines after frontmatter

**See** `@2-syntax/style-guide.instructions.md` for Vale linting rules.

## Step 6: Inline `applies_to` Usage

When specific content applies to certain products/versions, use inline `applies_to` directives.

### Syntax Rules (CRITICAL)

✅ **CORRECT - Multiple keys with separate directives:**
```markdown
{applies_to}`stack: preview 9.1` {applies_to}`serverless: preview`
```

✅ **CORRECT - Multiple values for same key:**
```markdown
{applies_to}`stack: preview 9.1, ga 9.2`
```

❌ **INCORRECT - Multiple keys in single directive:**
```markdown
{applies_to}`stack: preview 9.1, serverless: preview`
```

**See** `@2-syntax/applies-to.instructions.md` for complete `applies_to` mechanism.

## Quality Checklist for Page Openings

- [ ] Documentation type identified correctly
- [ ] H1 is unique, clear, specific, and searchable
- [ ] H1 includes anchor in brackets `[anchor-name]`
- [ ] Navigation title added if H1 > 50 characters
- [ ] Opening paragraph does NOT repeat frontmatter description
- [ ] Consecutive paragraphs in opening do NOT repeat each other
- [ ] Opening paragraph immediately conveys purpose and value
- [ ] Requirements section added (if not already present in first 50 lines)
- [ ] ALL substitutions used correctly (no product names hardcoded)
- [ ] **Acronyms spelled out on first use** with substitute in parentheses (e.g., "Elasticsearch Query Language ({{esql}})")
- [ ] **No version references to pre-9.0** (remove "version 8.x", "since 8.11", etc.)
- [ ] **Text formatting correct**: Bold for UI elements (buttons, apps, field labels), monospace for technical elements (commands, file paths, user inputs)
- [ ] Inline `applies_to` syntax correct (separate directives for multiple keys)
- [ ] Linting run and ALL errors fixed
- [ ] No specific counts before lists (use "several", "multiple" instead)
- [ ] Voice and tone consistent (friendly, direct, active)
- [ ] No directional language (above, below, left, right)
- [ ] Links are descriptive (not "click here")
- [ ] No content moved or duplicated from other sections

## Complete Examples

### Tutorial Opening

```markdown
# Build your first search experience with Elasticsearch [build-search-experience]

In this tutorial, you'll learn the fundamentals of building search applications with 
{{product.elasticsearch}}. You'll explore how to create indices, add documents, and run 
queries using the Query DSL. By the end, you'll understand the core workflows for 
implementing full-text search.

## Requirements

- Access to an {{product.elasticsearch}} cluster
- Basic knowledge of REST APIs and JSON
- Sample data provided, or you can use your own documents
```

### Tutorial Opening with Acronym and Proper Formatting

```markdown
# Query your data with ES|QL in Discover [esql-tutorial]

Elasticsearch Query Language ({{esql}}) makes it easier to explore data without leaving 
**Discover**. This tutorial helps you learn {{esql}} syntax fundamentals by building queries 
that filter, sort, and aggregate data.

## Requirements

- Access to {{product.kibana}}
- The `enableESQL` setting enabled in **Advanced Settings** (enabled by default)
- Sample web logs data or your own data

**Note:** Bold is used for **Discover** (app name) and **Advanced Settings** (UI section), 
while monospace is used for `enableESQL` (configuration setting name). No version is specified 
because {{esql}} has been available since Stack 9.0.
```

### How-To Opening

```markdown
# Troubleshoot high CPU usage in Elasticsearch nodes [troubleshoot-cpu]

High CPU usage can indicate indexing bottlenecks, complex queries, or garbage collection 
issues. This guide helps you diagnose the root cause and apply appropriate solutions.

## Requirements

- Access to {{product.elasticsearch}} cluster monitoring
- Admin permissions to review node statistics and logs
- Understanding of basic {{product.elasticsearch}} cluster architecture
```

### Reference Opening

```markdown
# Elasticsearch Query DSL reference [query-dsl-reference]

The Query DSL (Domain Specific Language) is a JSON-based language for defining searches 
in {{product.elasticsearch}}. It provides a comprehensive set of query and filter options 
for retrieving precisely the documents you need.

This reference covers:
- Full-text queries for analyzed text fields
- Term-level queries for exact matches
- Compound queries that combine multiple queries
- Specialized queries for geo, shape, and ML data
```

### Explanation Opening

```markdown
# How Elasticsearch performs distributed search [distributed-search]

{{product.elasticsearch}} distributes search requests across multiple shards and nodes to 
achieve speed and scalability. Understanding the query and fetch phases helps you optimize 
search performance and troubleshoot slow queries.

When you execute a search, {{product.elasticsearch}} coordinates the request across all 
relevant shards, merges results, and returns them to the client. This distributed model 
enables horizontal scaling but introduces complexity in scoring, sorting, and aggregation.
```

### Overview Page Opening

```markdown
# Discover [discover]

**Discover** is the primary tool for exploring your data in {{product.kibana}}. Search 
and filter documents, analyze field structures, visualize patterns, and save your findings 
to reuse later or share with dashboards. Whether you're investigating issues, analyzing 
trends, or validating data quality, **Discover** provides a flexible interface for 
understanding what's in your {{product.elasticsearch}} indices.
```

**Note:** Overview pages do NOT include a Requirements section. They focus on value 
proposition and key capabilities, guiding users to child pages for specific tasks.

## General Guidelines

1. **Front-load important information**: Put critical details in first 3-4 lines
2. **Use complete sentences**: Avoid bullet-point style in opening paragraphs
3. **Be concise**: Each sentence should add value (2-4 sentences for opening paragraph)
4. **Link strategically**: Only link to essential prerequisites
5. **Avoid redundancy**: Don't repeat H1 or frontmatter description
6. **Use bold for key terms**: On first mention of important concepts
7. **Consider SEO**: Include related search terms naturally
8. **Comply with Vale linting**: Follow all Elastic style rules
9. **Use correct inline `applies_to` syntax**: Separate directives for multiple keys
10. **Avoid specific counts before lists**: Use "several", "multiple", "various"

### Critical: Don't Move or Duplicate Content

**NEVER move content from other sections** of the document into the opening. Common mistakes:
- ❌ Moving tip/note blocks from later sections into the opening
- ❌ Duplicating procedural steps from the body into Requirements
- ❌ Including detailed explanations that belong in the main content
- ❌ Copying examples or code snippets to the opening

**The opening should be original content** that:
- ✅ Introduces the topic
- ✅ States purpose and value
- ✅ Lists prerequisites (simple checklist only)
- ✅ Stays focused on the first 10-15 lines

## Related Instructions

- **Core overview**: See `@1-core/AGENTS.md`
- **Writing workflow**: See `@1-core/writing-workflow.instructions.md`
- **Documentation types**: See `@3-tasks/documentation-structure.instructions.md`
- **Substitutions**: See `@2-syntax/substitutions.instructions.md`
- **applies_to mechanism**: See `@2-syntax/applies-to.instructions.md`
- **Style guide**: See `@2-syntax/style-guide.instructions.md`
- **Frontmatter**: See `@2-syntax/frontmatter-structure.instructions.md`
- **Descriptions**: See `@3-tasks/frontmatter-description.instructions.md`
