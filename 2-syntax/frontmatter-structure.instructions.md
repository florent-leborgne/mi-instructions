# Frontmatter Structure for Elastic Documentation

Every Markdown file **MUST** begin with YAML frontmatter. This metadata controls how the page is displayed, filtered, and discovered.

## Required Frontmatter Elements

### 1. `applies_to` (MANDATORY)

Defines which products, deployment types, and versions the page applies to.

**Basic example:**
```yaml
---
applies_to:
  stack: ga
  serverless: ga
---
```

**With version:**
```yaml
---
applies_to:
  stack: ga 9.1.0
  serverless: ga
---
```

**See** `@2-syntax/applies-to.instructions.md` for complete guidance on the `applies_to` mechanism.

### 2. `products` (MANDATORY)

Lists which Elastic products the page documents.

```yaml
---
products:
  - kibana
  - elasticsearch
---
```

**Common product IDs:**
- `kibana`
- `elasticsearch`
- `logstash`
- `beats`
- `fleet`
- `apm`
- `observability`
- `security`

**Complete list:** https://elastic.github.io/docs-builder/syntax/frontmatter/#products

### 3. `description` (MANDATORY)

A concise meta description for search engines and page previews.

**Requirements:**
- Maximum 200 characters
- Include context with features/tools (e.g., "with Discover", "with Lens")
- Action-oriented verbs (e.g., "Explore", "Configure", "Analyze")
- Factual and impersonal (avoid "you can")
- Complete sentences without label prefixes
- **Use plain text only** - do NOT use Jinja2 substitutes like `{{kib}}` or `{{es}}` (not parsed in frontmatter)

**Good:**
```yaml
---
description: Create dashboards with visualizations, controls, and content from the library. Configure settings, organize panels, and save custom analytics views for data exploration.
---
```

**Bad:**
```yaml
---
description: Tutorial - Learn how to create dashboards in {{product.kibana}}.
---
```

**See** `@3-tasks/frontmatter-description.instructions.md` for detailed guidance and examples.

### 4. `navigation_title` (OPTIONAL)

Provides a shorter title for the table of contents when the H1 is too long.

**When to use:**
- H1 title exceeds ~50 characters
- Provides shorter title without losing clarity

**Example:**
```yaml
---
navigation_title: "Configure ML alerts"
---
# Configure alerting rules for anomaly detection in machine learning jobs
```

The `navigation_title` should be:
- Clear and descriptive (not just an abbreviation)
- Shorter than the H1 but still meaningful
- Written in sentence case

## Optional Frontmatter Elements

### `mapped_pages` (DO NOT EDIT)

Used for tracking page migrations and mappings. If present:
- **Don't edit** when present
- **Don't add** to files that don't have one

### Other Elements

Report but don't modify any other frontmatter elements you encounter.

## Complete Frontmatter Example

```yaml
---
applies_to:
  stack: ga
  serverless: ga
products:
  - kibana
description: Create visualizations with Lens drag-and-drop editor. Build charts, configure field formatting, and save visualizations to dashboards for data analysis.
navigation_title: "Create visualizations with Lens"
---
```

## Frontmatter Guidelines by Documentation Area

Different documentation areas may have specific requirements:

### For Kibana UI Documentation

```yaml
---
applies_to:
  stack: ga
  serverless: ga
products:
  - kibana
description: [200 character description]
---
```

### For Deployment/Installation Documentation

```yaml
---
applies_to:
  deployment: all
products:
  - elasticsearch
  - kibana
description: [200 character description]
---
```

### For API Reference Documentation

```yaml
---
applies_to:
  stack: ga
products:
  - elasticsearch
description: [200 character description]
---
```

## Auditing Frontmatter

When auditing existing documentation:

1. Check all required elements are present
2. Verify `applies_to` matches page content
3. Ensure `products` lists all relevant products
4. Validate `description` follows guidelines (see `@3-tasks/frontmatter-description.instructions.md`)
5. Add `navigation_title` if H1 is too long
6. Preserve version-specific `applies_to` values (don't change to generic `ga`)
7. Preserve availability indicators (don't change `unavailable` values)

**See** `@3-tasks/frontmatter-audit.instructions.md` for audit checklists.

## Common Mistakes to Avoid

❌ **Missing `applies_to`:**
```yaml
---
products:
  - kibana
description: Create dashboards
---
```

❌ **Using substitutes in description:**
```yaml
---
description: Configure {{product.kibana}} to connect to {{product.elasticsearch}}.
---
```

❌ **Missing `products`:**
```yaml
---
applies_to:
  stack: ga
description: Create dashboards
---
```

❌ **Description too long or not descriptive:**
```yaml
---
description: This guide shows you how to create dashboards with visualizations, controls, and content from the library, configure dashboard settings, organize panels using drag and drop, and save custom analytics views.
---
```

✅ **Correct:**
```yaml
---
applies_to:
  stack: ga
  serverless: ga
products:
  - kibana
description: Create dashboards with visualizations, controls, and content from the library. Configure settings, organize panels, and save custom analytics views for data exploration.
---
```

## Validation

After adding or updating frontmatter:

1. Verify all required fields are present
2. Check `applies_to` syntax is correct
3. Validate `description` length (≤200 characters)
4. Ensure no Jinja2 substitutes in frontmatter
5. Run linting to catch formatting errors

## Related Instructions

- **applies_to mechanism**: See `@2-syntax/applies-to.instructions.md` for complete details
- **Description writing**: See `@3-tasks/frontmatter-description.instructions.md` for patterns and examples
- **Frontmatter audit**: See `@3-tasks/frontmatter-audit.instructions.md` for audit procedures
- **Page openings**: See `@3-tasks/page-opening.instructions.md` for H1 and opening paragraph guidance


