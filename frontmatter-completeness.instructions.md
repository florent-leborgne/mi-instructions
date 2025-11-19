# Frontmatter Audit Instructions

Check that all markdown files in the specified folders and their subdirectories have proper frontmatter.

## Configuration (Customize for your documentation area)

Before running the audit, specify these requirements:

**`applies_to` requirements:**
- Required keys: `[list keys, e.g., "stack, serverless" or "stack, serverless, eck"]`
- Are all keys mandatory? `[yes/no]`
- If not mandatory, which keys are required? `[list required keys]`

**`products` requirements:**
- Required product IDs: `[list products, e.g., "kibana" or "elasticsearch, kibana"]`
- Can additional products be present? `[yes/no]`

**Example configurations:**

*For Kibana UI documentation in /explore-analyze and /solutions:*
- applies_to: Both `stack` and `serverless` keys required (mandatory)
- products: `kibana` required, additional products allowed


## Required Frontmatter Elements

Each file must have:

1. **`applies_to` element** (mandatory)
   - Verify presence of configured required keys
   - Values may be version-specific (e.g., `stack: ga 9.1`, `stack: preview 9.2`, `stack: deprecated 7.10`)
   - Values may indicate unavailability (e.g., `serverless: unavailable`)
   - Example structure:
     ```yaml
     applies_to:
       stack: ga
       serverless: ga
     ```
   - Flag files missing this element or missing required keys per configuration
   - Must follow guidelines in @frontmatter-appliesto.instructions.md

2. **`products` element** (mandatory)
   - Must include configured required product IDs
   - May include additional products (keep existing ones unless they conflict)
   - Suggest additional relevant products from: https://elastic.github.io/docs-builder/syntax/frontmatter/#products
   - Flag files missing this element or missing required products

3. **`description`** (mandatory)
   - Must follow guidelines in @frontmatter-description.instructions.md
   - Maximum 200 characters
   - Include context with features/tools
   - Action-oriented, value-focused, factual
   - Complete sentences without label prefixes
   - **Use plain text only** - do NOT use Jinja2 substitutes like `{{kib}}` or `{{es}}` (not parsed in frontmatter)

4. **`navigation_title`** (optional but recommended for long titles)
   - Add when H1 title exceeds ~50 characters
   - Provides shorter title for table of contents
   - Should be clear and descriptive (not just abbreviation)
   - Example:
     ```yaml
     navigation_title: "Configure ML alerts"
     ```
     For H1: "Configure alerting rules for anomaly detection in machine learning jobs"

5. **`mapped_pages` element** (optional)
   - Don't edit when present
   - Don't add to files that don't have one

6. **Other elements**
   - Report but don't modify any other frontmatter elements found

## Execution

1. Check all markdown files in specified folders recursively
2. Report files with issues based on configuration
3. Suggest or apply fixes for missing/incomplete frontmatter
4. Preserve version-specific applies_to values (don't change to generic `ga`)
5. Preserve availability indicators (don't change `unavailable` values)
6. Include subdirectories in the audit

## Quick Start Templates

### Template 1: Kibana UI Features

Configuration:
- applies_to: stack (mandatory), serverless (mandatory)
- products: kibana (mandatory)