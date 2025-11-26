# Writing Workflow for Elastic Documentation

This guide provides step-by-step workflows for common documentation tasks.

## Workflow 1: Creating a New Documentation Page

### Step 1: Determine Documentation Type

Before writing, classify what type of documentation you're creating:

- **Tutorial**: Learning-oriented, hands-on guide for beginners
- **How-To Guide**: Goal-oriented task instructions
- **Reference**: Technical specifications and API documentation
- **Explanation**: Conceptual overviews and architecture

**See** `@3-tasks/documentation-structure.instructions.md` for detailed criteria.

### Step 2: Create File with Frontmatter

Create a new `.md` file in the appropriate directory with complete frontmatter:

```yaml
---
applies_to:
  stack: ga
  serverless: ga
products:
  - kibana
description: [Write a 200-character description following guidelines]
---
```

**Requirements:**
- `applies_to`: MANDATORY - see `@2-syntax/applies-to.instructions.md`
- `products`: MANDATORY - list all relevant products
- `description`: MANDATORY - see `@3-tasks/frontmatter-description.instructions.md`
- `navigation_title`: Optional if H1 > 50 characters

**See** `@2-syntax/frontmatter-structure.instructions.md` for details.

### Step 3: Write H1 and Opening

Write the H1 title with anchor and opening paragraph:

```markdown
# Configure data views in Kibana [configure-data-views]

Data views define which {{product.elasticsearch}} indices to explore in {{product.kibana}}. 
This guide shows you how to create, configure, and manage data views for your data analysis needs.
```

**Requirements:**
- H1 must be unique, descriptive, and include anchor `[anchor-name]`
- Use substitutions (e.g., `{{product.kibana}}`, `{{esql}}`)
- Opening paragraph states purpose and value clearly
- Don't repeat the frontmatter description

**See** `@3-tasks/page-opening.instructions.md` for detailed guidance.

### Step 4: Structure Content by Type

Structure your content according to the documentation type:

**Tutorial:**
1. Introduction (what they'll build/learn)
2. Prerequisites
3. Step-by-step instructions (numbered)
4. Verification
5. Next steps

**How-To Guide:**
1. Introduction (problem/goal)
2. Prerequisites/Requirements section
3. Steps (numbered or sectioned)
4. Verification
5. Related information

**Reference:**
1. Introduction (what's documented)
2. Organized information (alphabetical or logical grouping)
3. Examples
4. Related references

**Explanation:**
1. Introduction (context and scope)
2. Conceptual development
3. Implications and applications
4. Related content

**See** `@3-tasks/documentation-structure.instructions.md` for complete structures.

### Step 5: Use Correct Syntax Throughout

As you write:

- **Substitutions**: Use `{{product.name}}` for products, `{{feature}}` for features
  - See `@2-syntax/substitutions.instructions.md`
- **Comments**: Add `%` comments for complex logic or version notes
  - See `@2-syntax/markdown-syntax.instructions.md`
- **Links**: Use absolute paths and descriptive text
  - See `@2-syntax/markdown-syntax.instructions.md`
- **Emphasis**: Bold for UI elements only, italics for new terms only
  - See `@2-syntax/style-guide.instructions.md`

### Step 6: Add to Navigation

Add the new page to `toc.yml` in the appropriate section:

```yaml
- file: discover.md
  children:
    - file: discover/discover-get-started.md
    - file: discover/search-and-filter.md
    - file: discover/your-new-page.md  # Add here
```

### Step 7: Run Linting

**IMMEDIATELY** after writing, run linting on your file:

1. Use the `read_lints` tool on your file
2. Check for:
   - Missing substitutions
   - Vale style errors
   - Formatting issues
3. Fix **ALL** errors before continuing

### Step 8: Verify Quality

Use the checklist from `@1-core/AGENTS.md`:

- [ ] All substitutions used correctly
- [ ] Frontmatter complete
- [ ] H1 unique and descriptive
- [ ] Opening paragraph clear and valuable
- [ ] Voice and tone consistent
- [ ] Accessibility requirements met
- [ ] Links absolute and descriptive
- [ ] Linting passed

## Workflow 2: Updating an Existing Page

### Step 1: Read Existing Content

Before making changes:

1. **Read the entire page** to understand context
2. **Read all comments** (marked with `%`) to understand history
3. **Note the `applies_to` tags** (page-level and inline)
4. **Check cross-references** to other pages

### Step 2: Make Changes

Update the content while:

- **Maintaining existing voice and tone**
- **Preserving accurate `applies_to` tags**
- **Using substitutions** (never hardcode product names)
- **Following existing structure** unless restructuring is needed

### Step 3: Update `applies_to` Tags (If Needed)

**ONLY update `applies_to` tags if:**
- Functionality is newly introduced
- Functionality changes lifecycle state (beta → ga)
- Feature is deprecated or removed
- Availability differs between products/deployments

**DO NOT update `applies_to` for:**
- Typo fixes
- Clarifications
- Formatting updates

**See** `@2-syntax/applies-to.instructions.md` for guidelines.

### Step 4: Add Comments for Your Changes

Add comments explaining significant changes:

```markdown
% Updated machine learning section with new anomaly detection features
% Added for Stack 9.1 release
% Agent: Claude, 2024-11-25
```

### Step 5: Run Linting Immediately

Run linting on the modified file:

1. Use `read_lints` tool
2. Fix ALL errors
3. Don't skip "minor" errors

### Step 6: Check Cross-References

If you've changed:
- Page structure significantly
- File names
- Section headings with anchors

Then check and update:
- Links from other pages
- `toc.yml` entries
- `redirects.yml` (if file moved/renamed)

## Workflow 3: Writing Page Openings (First 10 Lines)

This is critical for SEO and user engagement.

### Step 1: Write H1 with Anchor

```markdown
# Configure data views in Kibana [configure-data-views]
```

**Requirements:**
- Unique across all documentation
- Includes product/feature context
- Descriptive and searchable
- Has anchor in brackets

### Step 2: Write Opening Paragraph

**Based on documentation type:**

**For Tutorials:**
```markdown
In this tutorial, you'll learn the fundamentals of creating dashboards. You'll explore 
how to add visualizations, apply filters, and share your work with your team.
```

**For How-To Guides:**
```markdown
To enable anomaly detection for your data, you need to create a machine learning job.
This guide shows you how to configure detection rules, set bucket spans, and start the job.
```

**For Reference:**
```markdown
API keys provide secure, token-based authentication for applications accessing 
{{product.elasticsearch}}. Use API keys instead of usernames and passwords when 
integrating external applications.
```

**For Explanation:**
```markdown
Index lifecycle management automates the management of indices as they age. Understanding 
lifecycle phases, policies, and transitions helps you optimize storage costs and query 
performance for time-series data.
```

### Step 3: Add Requirements Section (If Needed)

Add a `## Requirements` section if there isn't already a requirements or prerequisites section within the first 50 lines:

```markdown
## Requirements

- Access to {{product.kibana}} with admin privileges
- At least one {{data-source}} configured
- Basic understanding of {{product.elasticsearch}} indices
```

### Step 4: Use Substitutions

Replace all product names and features with substitutions:
- `{{product.kibana}}` not "Kibana"
- `{{product.elasticsearch}}` not "Elasticsearch"
- `{{esql}}` not "ES|QL"
- `{{data-source}}` not "data view"

**See** `@2-syntax/substitutions.instructions.md` for complete list.

### Step 5: Run Linting on Opening

**IMMEDIATELY** run linting and fix:
- Missing substitutions
- Vale style errors (passive voice, forbidden words, etc.)
- Accessibility issues

Fix ALL errors in the opening section before continuing.

**See** `@3-tasks/page-opening.instructions.md` for complete guidance.

## Workflow 4: Auditing Frontmatter

### Step 1: Check Required Elements

Every page must have:
- [ ] `applies_to` (with appropriate keys)
- [ ] `products` (all relevant products listed)
- [ ] `description` (≤200 characters, plain text, no substitutions)

### Step 2: Verify `applies_to` Accuracy

- Does `applies_to` match page content?
- Are version numbers correct?
- Are lifecycle states current?

### Step 3: Validate Description

- Is it ≤200 characters?
- Does it follow guidelines? (action-oriented, value-focused, complete sentences)
- Does it use plain text (no Jinja2 substitutions)?

**See** `@3-tasks/frontmatter-description.instructions.md` for patterns.

### Step 4: Add Navigation Title If Needed

If H1 > 50 characters, add:

```yaml
navigation_title: "Shorter clear title"
```

### Step 5: Document Issues

Create a list of files needing updates, then fix systematically.

**See** `@3-tasks/frontmatter-audit.instructions.md` for audit procedures.

## Workflow 5: Handling File Renames or Moves

### Step 1: Update File Location

Move or rename the file in the filesystem.

### Step 2: Update toc.yml

Update all references to the file in `toc.yml`:

```yaml
# Old
- file: old-path/old-name.md

# New
- file: new-path/new-name.md
```

### Step 3: Add Redirect

Add an entry to `redirects.yml`:

```yaml
- from: /old-path/old-name
  to: /new-path/new-name
```

### Step 4: Update Internal Links

Search for links to the old file and update them:

```bash
grep -r "old-path/old-name" *.md
```

Update all found links to the new path.

### Step 5: Verify Build

Ensure documentation builds without errors after changes.

## Linting Best Practices

### When to Run Linting

- **Immediately** after creating new content
- **Immediately** after modifying content
- **Before** considering work complete
- After **every 3-5 files** when batch editing

### What to Check

1. **Substitution errors**: "Use substitute..." messages
2. **Vale errors**: Style violations, forbidden words
3. **Formatting errors**: Invalid Markdown syntax
4. **Link errors**: Broken internal links

### How to Fix

1. Read error message carefully
2. Understand which rule is violated
3. Fix using appropriate syntax/substitute
4. Re-run linting to verify fix
5. Don't skip or postpone fixes

## Cross-File Coordination

When your changes affect multiple files:

### Files to Update

1. **Content files**: The `.md` documentation files
2. **toc.yml**: Navigation structure
3. **redirects.yml**: URL redirects (for moves/renames)
4. **docset.yml**: Substitutions (only if adding new ones—ask first)

### Order of Operations

1. Update content files
2. Update toc.yml
3. Add redirects if needed
4. Run linting on all modified files
5. Verify navigation works correctly

## Quality Assurance Checklist

Before marking work complete:

### Content Quality
- [ ] Clear, concise, and accurate
- [ ] Follows voice and tone guidelines
- [ ] Uses correct documentation type structure
- [ ] All substitutions used correctly

### Technical Quality
- [ ] Frontmatter complete and correct
- [ ] `applies_to` tags accurate
- [ ] H1 unique and descriptive with anchor
- [ ] Links use absolute paths
- [ ] All cross-references valid

### Accessibility
- [ ] Alt text for all images
- [ ] Descriptive link text
- [ ] No directional language
- [ ] Plain language used

### Process
- [ ] Linting run and all errors fixed
- [ ] Comments added for complex changes
- [ ] toc.yml updated if needed
- [ ] redirects.yml updated if needed

## Getting Unstuck

If you're uncertain about:

- **Version information**: Ask the user
- **Feature availability**: Ask the user
- **Documentation type**: Review examples in `@3-tasks/documentation-structure.instructions.md`
- **Syntax**: Check relevant file in `2-syntax/`
- **Style**: Check `@2-syntax/style-guide.instructions.md`
- **Substitutions**: Check `@2-syntax/substitutions.instructions.md` and `docset.yml`

## Related Instructions

- **Overview**: See `@1-core/AGENTS.md`
- **Documentation types**: See `@3-tasks/documentation-structure.instructions.md`
- **Page openings**: See `@3-tasks/page-opening.instructions.md`
- **Style guide**: See `@2-syntax/style-guide.instructions.md`
- **All syntax references**: See files in `2-syntax/`


