# `applies_to` Mechanism - Complete Guide

**THIS IS CRITICAL TO YOUR FUNCTION.**

The `applies_to` tag filters content based on the user's selected product and version. This is the core mechanism enabling cumulative documentation where content for different versions, products, and deployment types co-exists within the **SAME** source files.

## Core Concept

Our documentation is **CUMULATIVE**. We do not publish separate docs for each product version. Instead:
- Content for all versions exists in the same files
- The `applies_to` tag controls which content displays to which users
- Users see only what applies to their selected product/version/deployment

## When to Tag Content

**TAG content when:**
- A significant new feature is introduced → tag with the `M.N` version
- Functionality changes lifecycle state (e.g., `beta` to `ga`)
- A deprecation occurs → tag so it's clear from which version
- Availability differs between products/deployments
- **For Serverless**: When a feature/setting is no longer available, **REMOVE** it from documentation (Serverless only)

**DO NOT TAG:**
- Content-only changes (typo fixes, clarifications, formatting)
- Long-existing features available before the base version

**If version/availability information is not available, ASK THE USER.**

## Three Levels of Application

### 1. Page-Level (MANDATORY)

Every page **MUST** have `applies_to` in frontmatter. This sets the default for the entire page.

```yaml
---
applies_to:
  stack: ga
  serverless: ga
---
```

### 2. Section-Level

On the line **AFTER** a heading. Applies to all content until the next heading of the same or higher level.

````markdown
## A section for a specific version
```{applies_to}
stack: ga 9.1
```
This content only shows for Stack 9.1+.
````

### 3. Inline

Within a line of text. Used for individual sentences, phrases, or list items.

```markdown
This feature is available for {applies_to}`stack: ga 9.0`.
```

## Syntax and Valid Values

### Basic Structure

```
<key>: <lifecycle> <version>
```

### Keys

- **`stack`**: The Elastic Stack (including any Elastic Stack components)
- **`serverless`**: Elastic Cloud Serverless
  - Can be nested: `security`, `elasticsearch`, `observability`
- **`deployment`**: Specific deployment types
  - `ess`: Elastic Cloud Hosted (also referred to as `ech`)
  - `ece`: Elastic Cloud Enterprise
  - `eck`: Elastic Cloud on Kubernetes
  - `self`: Self-managed deployments
- **`product`**: Products with unique versioning
  - APM agents: `apm_agent_dotnet`, `apm_agent_go`, `apm_agent_java`, `apm_agent_node`, `apm_agent_php`, `apm_agent_python`, `apm_agent_ruby`, `apm_agent_rum`
  - `curator`: Elasticsearch Curator
  - `ecctl`: Elastic cloud control
  - EDOT products: `edot_android`, `edot_cf_aws`, `edot_cf_azure`, `edot_collector`, `edot_dotnet`, `edot_ios`, `edot_java`, `edot_node`, `edot_php`, `edot_python`

### Lifecycle States

- `preview`: Technical preview
- `beta`: Beta release
- `ga`: Generally available
- `deprecated`: Will be removed in the future
- `removed`: No longer available from this version forward
- `unavailable`: The feature does not exist in this context

### Version Formats

- `Major.Minor` (e.g., `9.1`)
- `Major.Minor.Patch` (e.g., `9.1.2`)

**Note**: Versions are always rendered in `Major.Minor.Patch` format regardless of input. The build system automatically sorts multiple versions in descending order (newest first).

## Guidelines by Product Type

### Versioned Products (e.g., Elastic Stack)

When a feature's lifecycle changes, **APPEND** the new state. The tag shows the history.

```markdown
stack: ga 9.1, preview 9.0
```

**Ordering**: Always put newest version first.

**For long-standing features**: Use `stack: ga` without version if available before base version (9.0.0)

### Unversioned Products (e.g., Serverless)

When a feature's lifecycle changes, **REPLACE** the old state with the new one.

Change `serverless: preview` to `serverless: ga` (don't keep both).

### Mixed Versioned and Unversioned

When documenting features shared between Serverless and Stack:

```yaml
applies_to:
  stack: ga 9.1
  serverless: ga
```

Lifecycle states may differ (e.g., GA in Serverless but Preview in Stack 9.0).

## Inline Syntax Rules (CRITICAL)

**You can specify multiple values for the SAME key, but NOT multiple keys in a single directive.**

✅ **CORRECT - Multiple keys using separate directives:**
```markdown
{applies_to}`stack: preview 9.1` {applies_to}`serverless: preview`
```

✅ **CORRECT - Multiple values for the same key:**
```markdown
{applies_to}`stack: preview 9.1, ga 9.2`
```

❌ **INCORRECT - Multiple keys in single directive:**
```markdown
{applies_to}`stack: preview 9.1, serverless: preview`
```

## Badge Placement Rules

### Headings
Use a section-level annotation on the line **AFTER** the heading. **NEVER** use inline annotation in a heading.

### Lists (Ordered/Unordered)
Place inline annotation at the **BEGINNING** of the list item's text.

```markdown
- {applies_to}`stack: ga 9.1` This feature is only in Stack 9.1+
```

### Definition Lists
Place inline annotation at the **END** of the term if it applies to the entire item (term + definition).

```markdown
Term {applies_to}`stack: ga 9.1`
: Definition text here
```

### Tables
- **Whole row**: Place annotation at the end of text in the **FIRST** column
- **Single cell**: Place annotation at the end of text in that cell

### Admonitions, Tabs, Dropdowns
Place annotation at the **BEGINNING** of the content within the element.

## Using `unavailable`

Use `unavailable` **sparingly**. By default, communicate that content doesn't apply by simply **not specifying** that context.

Use `unavailable` only when:

1. **High risk of confusion**: Feature available in 2 of 3 serverless project types
   ```yaml
   serverless:
     elasticsearch: ga
     security: ga
     observability: unavailable
   ```

2. **Explicitly excluding from broad applicability**: Page applies broadly but feature unavailable in one context
   ```yaml
   stack: ga
   serverless: unavailable
   ```

## Page-Level Frontmatter Examples

### Basic Examples

**Stack and Serverless (both GA):**
```yaml
---
applies_to:
  stack: ga
  serverless: ga
---
```

**Stack with specific version:**
```yaml
---
applies_to:
  stack: ga 9.1.0
  serverless: ga
---
```

**All deployment types:**
```yaml
---
applies_to:
  deployment: all
---
```

**Specific deployment types:**
```yaml
---
applies_to:
  deployment:
    ece: ga
    self: ga
---
```

**Serverless with specific project types:**
```yaml
---
applies_to:
  serverless:
    elasticsearch: ga
    security: ga
    observability: unavailable
---
```

**Multiple lifecycle states (versioned product):**
```yaml
---
applies_to:
  stack: ga 9.1, preview 9.0
  serverless: ga
---
```

## Complex Version Scenarios

### Feature Backports
When features appear in multiple versions simultaneously:
```markdown
{applies_to}`stack: ga 9.1.5, ga 9.0.8, ga 8.15.3`
```

### Gradual Rollouts
When features deploy progressively:
```markdown
{applies_to}`serverless: ga` {applies_to}`ess: preview` {applies_to}`self: unavailable`
```

### Deprecation Timelines
Show removal planning:
```markdown
{applies_to}`stack: removed 10.0, deprecated 9.5, ga 9.0`
```

## Key Ordering

The build system automatically orders multiple keys consistently:
1. Stack/Serverless: Stack, Serverless
2. Deployment types: ECH, ECK, ECE, Self-Managed
3. Products: ECCTL, Curator, EDOT items (alphabetically), APM Agents (alphabetically)

**Important**: Key ordering only works if all keys are declared in the same directive.

## Common Mistakes to Avoid

❌ **Don't tag content-only changes:**
```yaml
# WRONG - just fixed a typo
applies_to:
  stack: ga 9.1.0
```

❌ **Don't add unnecessary unavailable tags:**
```yaml
# WRONG - page only about ECH, no need to exclude others
applies_to:
  deployment:
    ech: ga
  serverless: unavailable  # unnecessary
```

❌ **Don't forget page-level tags:**
```yaml
# WRONG - missing applies_to entirely
---
title: My Page
---
```

✅ **Always include page-level applicability:**
```yaml
# CORRECT
---
applies_to:
  stack: ga
  serverless: ga
---
```

## When Updating Documentation for Product Changes

1. **Assess impact**: Determine if changes affect existing tagged content
2. **Update applies_to tags**: Add new lifecycle states or versions
3. **Check cross-references**: Ensure linked content remains accurate
4. **Verify navigation**: Confirm no broken internal links
5. **Test procedures**: Validate any step-by-step instructions

## Related Instructions

- **Frontmatter structure**: See `@2-syntax/frontmatter-structure.instructions.md`
- **Style guide**: See `@2-syntax/style-guide.instructions.md`
- **Page openings**: See `@3-tasks/page-opening.instructions.md`


