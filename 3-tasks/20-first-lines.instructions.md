# 20 First Lines - Quick Optimization Task

This is a lightweight task focused on optimizing the first 20 lines of existing documentation pages (frontmatter + opening content).

## Scope

**This task ONLY covers:**
- Frontmatter completeness and accuracy
- H1 title optimization
- Opening paragraph (first 2-4 lines after H1)
- Requirements section (if missing)
- Substitutions in the opening
- Basic linting of opening content

**This task does NOT cover:**
- Full document restructuring
- Content type reorganization
- Rewriting entire sections
- Changing document structure beyond the opening

## ⚠️ STOP - Check These BEFORE Optimizing ANY File

Before making any changes to a file, check these two critical conditions:

### 🚫 CRITICAL: Do NOT Modify Important/Warning Admonitions

**If you see `::::{important}` or `::::{warning}` admonitions in the first ~20 lines:**

- ❌ **DO NOT rewrite the content**
- ❌ **DO NOT change the formatting** (including title after the dash)
- ❌ **DO NOT move or remove it**
- ❌ **DO NOT "improve" the wording**
- ✅ **ONLY optimize content AROUND it** (H1, opening paragraph, requirements)

**❌ WRONG Example - Don't do this:**
```markdown
Original:
::::{important} - Background search replaces Search sessions
Background search is a feature introduced in version 9.2. It replaces 
the deprecated **Search sessions** feature.
::::

Changed to (WRONG):
::::{important}
Background search replaces Search sessions. This feature was introduced 
in version 9.2 and replaces the deprecated Search sessions feature.
::::
```

**✅ CORRECT - Keep it exactly as-is:**
Leave the admonition completely unchanged, including title, line breaks, and wording.

**Why:** These admonitions contain critical information deliberately placed for immediate visibility. They were carefully written and positioned.

### 🔍 Check: Is This an Overview Page?

**Overview pages have `children:` in toc.yml and need different treatment:**

- ❌ **DO NOT add a Requirements section** to overview pages
- ✅ **DO add key capabilities** as a bulleted list
- ✅ **DO focus on value proposition**

**How to check:** Look in the nearest `toc.yml` for entries like:
```yaml
- file: discover.md          # ← Has children = overview page
  children:
    - file: discover/child-page.md
```

## Instructions to Follow

### 1. Frontmatter Audit
Run: `@3-tasks/frontmatter-audit.instructions.md`

**What to check:**
- `applies_to` present and accurate
- `products` lists all relevant products
- `description` follows guidelines (≤200 chars, plain text, no substitutions, **content type at START for tutorials/troubleshooting/reference**)
- `navigation_title` added if H1 > 50 characters

**References needed:**
- `@2-syntax/frontmatter-structure.instructions.md` - For requirements
- `@2-syntax/applies-to.instructions.md` - For applies_to syntax
- `@3-tasks/frontmatter-description.instructions.md` - For description patterns

### 2. Page Opening Optimization
Run: `@3-tasks/page-opening.instructions.md`

**What to optimize:**
- H1 title (unique, descriptive, with anchor)
- Opening paragraph that:
  - Defines what the feature/tool/capability IS (when relevant)
  - Explains what it DOES and how it works
  - Communicates VALUE and benefits
  - States the page purpose/scope
  - **Don't sacrifice useful definitions for brevity**
- Requirements section (add if appropriate - see dedicated guidelines)
- Use substitutions correctly (no hardcoded product names)
- Remove version references to pre-9.0 (these docs are for Stack 9+)
- Fix all linting errors in opening section

**References needed:**
- `@3-tasks/requirements-section.instructions.md` - For Requirements section guidelines
- `@2-syntax/substitutions.instructions.md` - For product names and features
- `@2-syntax/style-guide.instructions.md` - For Vale linting rules
- `@2-syntax/applies-to.instructions.md` - For inline applies_to syntax (if needed)

### 3. Quick Documentation Type Identification

Quickly identify the page type - this is CRITICAL for both description and opening style:
- **Tutorial**: Learning-oriented, "Get started with..."
- **How-To**: Goal-oriented, "Configure...", "Troubleshoot..."
- **Reference**: Technical specs, "[Feature] settings"
- **Explanation**: Understanding-oriented, "How [X] works"
- **Overview**: Parent pages with `children:` in toc.yml

**Why this matters:**
- **Descriptions** must follow content type patterns (e.g., tutorials start with "Step-by-step tutorial for...")
- **Opening style** varies by type (tutorials focus on learning outcomes, how-tos on solutions)
- **Requirements sections** are NOT added to overview pages

This does NOT involve restructuring the document - just identifying the type to write appropriately.

## Workflow

For each file:

1. **Read existing frontmatter and opening** (first ~20 lines)
2. **Check frontmatter** completeness
3. **Identify doc type** (Tutorial/How-To/Reference/Explanation/Overview) - **CRITICAL for BOTH description pattern AND opening style**:
   - **Tutorials**: Description must start with "Step-by-step tutorial for..."
   - **Reference pages**: Work "reference" naturally into description
   - **Troubleshooting**: Start description with "Troubleshooting guide for..."
   - **Standard how-to/procedural**: No label prefix needed
4. **⚠️ MANDATORY PRE-FLIGHT CHECKS - DO THIS BEFORE MAKING ANY CHANGES:**
   - **Check for important/warning admonitions** in first ~20 lines → If found, **DO NOT modify them**
   - **Check toc.yml for `children:`** → If present, this is an overview page (no Requirements section)
   - **If either condition exists, mark it and remember it throughout all subsequent steps**
5. **Optimize H1** if needed (keep admonitions unchanged if present)
6. **Improve opening paragraph** if needed (work around admonitions, don't touch them)
7. **Add Requirements section** if appropriate (see `@3-tasks/requirements-section.instructions.md` - SKIP if overview page, obvious prerequisites, or would add no value)
8. **Replace hardcoded names** with substitutions (but not inside admonitions you're preserving)
9. **Remove pre-9.0 version references** (e.g., change "version 8.11 or later" to just "{{product.kibana}}")
10. **Run linting** on the file
11. **Fix all errors** in the opening section
12. **Move to next file**

## Special Scenarios

### ⚠️ Scenario 1: Pages with Important/Warning Admonitions (CRITICAL)

**🚫 NEVER MODIFY `important` or `warning` admonitions in the first ~20 lines**

This is the most common mistake. These admonitions are:
- Deliberately positioned for immediate visibility
- Carefully worded for critical user information
- Often include formatting (like titles after dashes) that must be preserved

**What you CAN do:**
- ✅ Optimize content AROUND the admonition (H1, opening paragraph, requirements)
- ✅ Leave the admonition in its current position (before or after opening paragraph)

**What you CANNOT do:**
- ❌ Rewrite any words inside the admonition
- ❌ Change formatting (line breaks, bold, titles)
- ❌ Move it to a different position
- ❌ Remove it
- ❌ "Improve" it in any way

**Example of what to preserve:**

```markdown
# Feature name [anchor]

Opening paragraph describing the feature...

::::{important} - Background search replaces Search sessions

Background search is a feature introduced in version 9.2. It replaces the deprecated **Search sessions** feature.
If you have been using search sessions and upgrade to 9.2, your search sessions aren't lost and become background searches.
::::

Rest of content...
```

**In this example:**
- The title after the dash (`- Background search replaces Search sessions`) must stay
- The line breaks must stay
- The exact wording must stay
- The position relative to other content must stay
- You can ONLY edit the "Opening paragraph" and "Rest of content" parts

**Why:** Important and warning admonitions contain critical information that users must see immediately. These are deliberately placed early in the page.

### Scenario 2: Overview Pages

**Overview pages are parent pages that introduce a feature or section.** They are typically:
- Short (often just 1-2 sections)
- Listed in `toc.yml` as parent entries with `children`
- Named simply (e.g., `discover.md`, `dashboards.md`, `transforms.md`)
- Focused on introducing what the feature is and why it matters

**For overview pages:**

- ❌ **Do NOT add a Requirements section**
- ✅ **Focus the opening on:**
  - Feature value proposition (what it does, why it matters)
  - Key capabilities (summarize 3-5 main capabilities)
  - Links to child pages for specific tasks
- ✅ **Extract key capabilities** from child page titles and descriptions

**How to identify overview pages:**

1. Check the nearest `toc.yml` file
2. Look for entries with `children:` - these are overview pages
3. Overview pages are typically shorter and more conceptual

**Example from toc.yml:**

```yaml
- file: discover.md          # ← This is an overview page (has children)
  children:
    - file: discover/discover-get-started.md
    - file: discover/document-explorer.md
    - file: discover/try-esql.md
```

**Example overview page opening:**

```markdown
# Discover [discover]

**Discover** is the primary tool for exploring your data in {{product.kibana}}. 
Search and filter documents, analyze field structures, visualize patterns, and 
save your findings to reuse later or share with dashboards. Whether you're 
investigating issues, analyzing trends, or validating data quality, **Discover** 
provides a flexible interface for understanding what's in your 
{{product.elasticsearch}} indices.

Key capabilities:
- Search with KQL, Lucene, or {{esql}} queries
- Analyze field statistics and distributions
- Create visualizations from your data
- Save searches for reuse and sharing
- Run pattern analysis on log data
```

**Why:** Overview pages serve as landing pages that orient users to a feature area. They need to communicate value and guide users to specific tasks, not list prerequisites.

### Version Handling

**These docs are for Elastic Stack 9+. Remove references to earlier versions:**

**Changes to make:**
- ❌ "Access to {{product.kibana}} (version 8.0 or later)" → ✅ "Access to {{product.kibana}}"
- ❌ "Requires {{product.elasticsearch}} 8.11+" → ✅ "Access to {{product.elasticsearch}}"
- ❌ "Available since 8.15" → ✅ Remove this phrase entirely

**Only keep version if feature is AFTER 9.0:**
- ✅ "Access to {{product.kibana}} (version 9.1 or later)" - if feature introduced in 9.1
- ✅ "Requires {{product.elasticsearch}} 9.2+" - if feature introduced in 9.2

## What NOT to Do

**🚫 MOST CRITICAL - Never Do This:**
- ❌ **NEVER modify, rewrite, move, or remove important/warning admonitions** in the first ~20 lines
  - Don't change wording
  - Don't change formatting (line breaks, titles, bold)
  - Don't "improve" them
  - Keep them EXACTLY as written

**Standard Restrictions:**
- ❌ Don't restructure entire documents  
- ❌ Don't reorganize sections beyond the opening  
- ❌ Don't rewrite content outside the first 20 lines  
- ❌ Don't change document types or split pages  
- ❌ Don't update toc.yml (unless files are renamed)  
- ❌ **Don't move or duplicate content** from other sections into the opening  
- ❌ **Don't copy tip/note blocks** from later in the document to the opening  
- ❌ **Don't add Requirements sections to overview pages** (parent pages with children in toc.yml)  
- ❌ **Don't include procedural details** in Requirements that belong in the main body  
- ❌ **Don't mention versions prior to 9.0** (e.g., "version 8.0 or later", "available since 8.11")  

## Batch Processing

When working on a folder:
- Process 3-5 files at a time
- Run linting after each batch
- Fix all errors before moving to next batch

## Success Criteria

Each file should have:

**🚫 CRITICAL - Check First:**
- ✅ **Important/warning admonitions COMPLETELY UNCHANGED** if present near the start (including titles, line breaks, exact wording)

**Standard Optimization:**
- ✅ Complete, accurate frontmatter
- ✅ Clear, unique, searchable H1 with anchor
- ✅ Opening paragraph that:
  - Defines what the feature/tool IS (when relevant)
  - Explains what it DOES and how it works
  - Communicates VALUE and benefits
  - States page purpose and scope
  - **Preserves useful definitions and explanations** (don't over-simplify)
- ✅ Requirements section (if appropriate - **NOT for overview pages**)
- ✅ **For overview pages**: Value proposition and key capabilities clearly stated
- ✅ All substitutions used correctly in opening
- ✅ **Acronyms spelled out on first use** (e.g., "Elasticsearch Query Language ({{esql}})")
- ✅ **Correct text formatting**: Bold for UI elements (buttons, apps, field labels), monospace for technical elements (commands, paths, inputs)
- ✅ **No pre-9.0 version references** (removed "version 8.x", "since 8.11", etc.)
- ✅ Zero linting errors in first 20 lines
- ✅ Appropriate voice and tone
- ✅ No content duplicated or moved from other sections

## Related Instructions

**Core workflow:**
- `@1-core/writing-workflow.instructions.md` - For general guidance

**This task uses:**
- `@3-tasks/frontmatter-audit.instructions.md` - Main task file
- `@3-tasks/page-opening.instructions.md` - Main task file
- `@3-tasks/requirements-section.instructions.md` - Detailed Requirements guidelines
- `@2-syntax/substitutions.instructions.md` - Reference
- `@2-syntax/applies-to.instructions.md` - Reference
- `@2-syntax/frontmatter-structure.instructions.md` - Reference
- `@2-syntax/style-guide.instructions.md` - Reference
- `@3-tasks/frontmatter-description.instructions.md` - Reference

**NOT used for this task:**
- `@3-tasks/documentation-structure.instructions.md` - Only for full document organization
