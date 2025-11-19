# Frontmatter `applies_to` Tags - Instructions for Analysis

## Overview

In Elastic docs (Docs V3), cumulative documentation uses `applies_to` tags to indicate which products, deployment types, and versions content applies to. **Page-level `applies_to` tags in frontmatter are MANDATORY for every page.**

## Basic Structure

The `applies_to` directive uses this format:

```
<key>: <lifecycle> <version>
```

## Valid Values

### Keys

`applies_to` accepts the following keys:

- **`serverless`**: Applies to Elastic Cloud Serverless
  - `security`: Serverless security projects
  - `elasticsearch`: Serverless search projects  
  - `observability`: Serverless observability projects
- **`stack`**: Applies to the Elastic Stack (including any Elastic Stack components)
- **`deployment`**: Applies to specific deployment type(s)
  - `ece`: Elastic Cloud Enterprise
  - `eck`: Elastic Cloud on Kubernetes
  - `self`: Self-managed deployments
  - `ess`: Elastic Cloud Hosted (also referred to as `ech`)
- **`product`**: Applies to products with unique versioning schemes
  - APM agents: `apm_agent_dotnet`, `apm_agent_go`, `apm_agent_java`, `apm_agent_node`, `apm_agent_php`, `apm_agent_python`, `apm_agent_ruby`, `apm_agent_rum`
  - `curator`: Elasticsearch Curator
  - `ecctl`: Elastic cloud control
  - EDOT products: `edot_android`, `edot_cf_aws`, `edot_cf_azure`, `edot_collector`, `edot_dotnet`, `edot_ios`, `edot_java`, `edot_node`, `edot_php`, `edot_python`

### Lifecycle States

- `preview` (technical preview)
- `beta`
- `ga` (generally available)
- `deprecated`
- `removed`
- `unavailable`

### Version Formats

- `Major.Minor` (e.g., `9.1`)
- `Major.Minor.Patch` (e.g., `9.1.2`)

**Note**: Versions are always rendered in `Major.Minor.Patch` format regardless of input format. The build system automatically sorts multiple versions in descending order (newest first).

## When to Include `applies_to` in Frontmatter

### MANDATORY

**Every page MUST include page-level `applies_to` tags** to indicate which product or deployment type the content applies to.

### Generally Required

Include frontmatter `applies_to` tags when:

1. **Defining overall page applicability**: Always specify which products, deployment types, or versions the page applies to
2. **Functionality is added**: If the page documents functionality added in a specific release
3. **Functionality changes state**: If the page's overall applicability involves lifecycle changes (`preview`, `beta`, `ga`, `deprecated`, `removed`)
4. **Availability varies**: If page-level availability differs across products or deployment types

## When NOT to Tag in Frontmatter

Do NOT add version-specific tags in frontmatter when:

1. **Content-only changes**: Fixing typos, formatting updates, or documentation improvements that don't reflect feature lifecycle changes
2. **Long-existing features**: Adding documentation for features that existed before the base version (e.g., Stack 9.0.0)
3. **Already available everywhere**: If the page content has been available in all relevant contexts since before the base version

## Frontmatter Syntax Examples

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

### Advanced Examples

**Mixed deployment types and serverless:**
```yaml
---
applies_to:
  deployment:
    ech: ga
  serverless: ga
---
```

**Stack covering all versions:**
```yaml
---
applies_to:
  stack: all
  serverless:
    security: all
---
```

**Specific product with versioning:**
```yaml
---
applies_to:
  product:
    apm_agent_java: ga 1.2.0
---
```

## Guidelines by Product Type

### Versioned Products (e.g., Elastic Stack)

- **New features**: Include the lifecycle state and version when introduced (e.g., `stack: ga 9.1.0`)
- **Lifecycle changes**: Append new lifecycle states with versions (e.g., `stack: ga 9.1, preview 9.0`)
- **Long-standing features**: Use `stack: ga` without version if available before base version (9.0.0)
- **Use `all`**: For content applicable across all supported versions

### Unversioned Products (e.g., Serverless, Elastic Cloud)

- **New GA features**: If already labeled at page level, no additional versioning needed
- **Preview/Beta features**: Label with lifecycle state (e.g., `serverless: preview`)
- **Lifecycle changes**: Replace previous lifecycle state with new state (don't keep both)
- **Do NOT use date-based versioning**: `applies_to` does not accept date-based versions

### Mixed Versioned and Unversioned

When documenting features shared between Serverless and Stack:
- Include both keys
- Use versioning for Stack where applicable
- Use appropriate lifecycle state for Serverless
- Consider that lifecycle states may differ (e.g., GA in Serverless but Preview in Stack 9.0)

## Key Ordering

The build system automatically orders multiple keys consistently:
1. Stack/Serverless: Stack, Serverless
2. Deployment types: ECH, ECK, ECE, Self-Managed
3. Products: ECCTL, Curator, EDOT items (alphabetically), APM Agents (alphabetically)

**Important**: Key ordering only works if all keys are declared in the same directive.

## When to Use `unavailable`

Use `unavailable` sparingly. By default, communicate that content doesn't apply by simply **not specifying** that context.

Use `unavailable` only when:

1. **High risk of confusion**: Feature available in 2 of 3 serverless project types
   ```yaml
   applies_to:
     serverless:
       elasticsearch: ga
       security: ga
       observability: unavailable
   ```

2. **Explicitly excluding from otherwise broad applicability**: Page applies broadly but feature unavailable in one context
   ```yaml
   applies_to:
     stack: ga
     serverless: unavailable
   ```

**Do NOT**: Overload with unnecessary exclusions (e.g., don't add `serverless: unavailable` to a page only about Elastic Cloud Hosted)

## Common Scenarios

### Scenario: Page applies to both Stack and Serverless
```yaml
---
applies_to:
  stack: ga
  serverless: ga
---
```

### Scenario: Feature released in Serverless first, then Stack
```yaml
---
applies_to:
  stack: preview 9.1
  serverless: ga
---
```

### Scenario: Page about all deployment types
```yaml
---
applies_to:
  deployment: all
---
```

### Scenario: Page about specific deployment type and Serverless
```yaml
---
applies_to:
  deployment:
    ech: ga
  serverless: ga
---
```

### Scenario: Feature added in specific Stack version
```yaml
---
applies_to:
  stack: ga 9.1.0
---
```

### Scenario: Feature removed but still relevant to older versions
```yaml
---
applies_to:
  stack: removed 9.1
  serverless: removed
---
```

### Scenario: Multiple patch versions
```yaml
---
applies_to:
  stack: ga 9.1.2, ga 9.0.6
---
```

## Important Tips

1. **Don't assume defaults**: Treat all products and deployment types equally
2. **Think across time**: Lifecycle changes with each release
3. **Consider publishing timing**: Content may be published before release (shows as "Planned")
4. **Avoid version numbers in prose**: Don't duplicate version info in adjacent text
5. **Order matters for readability**: Author newest version first (build system will auto-sort badges)
6. **Not a replacement for release notes**: GA features in Serverless may not need tagging but do need release notes

## Common Mistakes to Avoid

❌ **Don't tag content-only changes**
```yaml
# WRONG - just fixed a typo
applies_to:
  stack: ga 9.1.0
```

❌ **Don't add unnecessary unavailable tags**
```yaml
# WRONG - page only about ECH, no need to exclude others
applies_to:
  deployment:
    ech: ga
  serverless: unavailable  # unnecessary
```

❌ **Don't forget page-level tags**
```yaml
# WRONG - missing applies_to entirely
---
title: My Page
---
```

✅ **Always include page-level applicability**
```yaml
# CORRECT
---
applies_to:
  stack: ga
  serverless: ga
---
```

