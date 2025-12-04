# Requirements Section Guidelines

This guide explains when and how to add Requirements sections to documentation pages.

## Core Principle

**Add Requirements sections only when they provide real value to users.** Requirements should help users understand what they need before attempting a task, not just restate what's obvious from the page title or context.

## What to Include in Requirements

### ✅ Always Include

**1. Privileges**
- Specify the exact privilege level: **All**, **Read**, or **None**
- Specify which features need privileges (e.g., "Dashboard", "Saved Objects")
- Example: `**All** privilege for the **Dashboard** feature in {{product.kibana}}`

**Note:** In Kibana, per-feature privileges are named **All**, **Read**, and **None**. Do not use "Create", "Edit", or "Delete" as these are not valid Kibana privilege levels.

**2. Non-Obvious Prerequisites**
- Data that must be ingested first
- Data views or indices that must be configured
- External systems or services that must be set up
- Files that must be prepared (NDJSON exports, configuration files)
- Special licenses or feature flags
- Specific versions when a feature requires newer versions
- Multiple steps of prior configuration

**Examples of good prerequisites:**
```markdown
- [Data indexed into {{product.elasticsearch}}](/manage-data/ingest.md) and a [data view](../data-views.md) configured.
- An NDJSON file containing the dashboard and its related objects.
- A target dashboard to navigate to (for dashboard drilldowns).
- A URL template that can include dynamic variables (for URL drilldowns).
- Access to **Stack Management** in {{product.kibana}}.
```

### ❌ Don't Include

**1. Obvious Prerequisites from Page Context**
- "An existing dashboard" on a page titled "Edit a dashboard"
- "An existing dashboard with panels" on a page about arranging panels
- "A dashboard open in Edit mode" when the page is about editing tasks
- "Access to {{product.kibana}}" (everyone reading docs has this)

**2. Generic System Requirements**
- Don't mention that Kibana or Elasticsearch must be installed/running
- Users reading feature docs already have the Stack set up

**Examples of requirements to avoid:**
```markdown
❌ An existing dashboard to modify
❌ An existing dashboard with at least one panel
❌ Access to {{product.kibana}}
❌ {{product.elasticsearch}} must be running
```

## When to Add a Requirements Section

### Use H2 Section Format When:

**1. The page has other H2 sections**
- Requirements section fits naturally into the page structure
- Maintains consistent heading hierarchy

**2. Requirements need explanation or have multiple items**
- Multiple prerequisites that benefit from a bulleted list
- Any prerequisite that needs a tip, note, or additional context

**Example:**
```markdown
## Requirements [feature-requirements]

To create dashboards, you need:

* [Data indexed into {{product.elasticsearch}}](/manage-data/ingest.md) and a [data view](../data-views.md). A data view is a subset of your {{product.elasticsearch}} data, and allows you to load the right data when building a visualization or exploring it.

  ::::{tip}
  If you don't have data at hand and still want to explore dashboards, you can import one of the [sample data sets](../../manage-data/ingest/sample-data.md) available.
  ::::

* **All** privilege for the **Dashboard** feature. If that's not the case, you might get a read-only indicator. A {{product.kibana}} administrator can [grant you the required privileges](../../deploy-manage/users-roles/kibana-privileges.md).
```

### Use Simple Paragraph When:

**1. Page has no other H2 sections or only 1-2 H2 sections**
- Adding an H2 for Requirements would make the page overly structured
- Requirements are simple and don't need explanation

**2. Single simple requirement**
- Just one permission or one prerequisite
- No explanation needed

**Example:**
```markdown
# Duplicate a dashboard [duplicate-dashboard]

Create a copy of an existing dashboard in {{product.kibana}} to customize it independently. You need the **Read** privilege for the source dashboard and the **All** privilege for the **Dashboard** feature.

1. Open the dashboard you want to duplicate.
2. Exit the edit mode...
```

### Skip Requirements Section When:

**1. Prerequisites are completely obvious**
- Page about viewing dashboards (obviously need Read permissions)
- Page about a feature everyone with access can use

**2. Very short procedural pages**
- 5-10 line quick reference pages
- Simple single-action procedures

**3. Reference or explanation pages**
- These describe features, not tasks
- Don't need prerequisite information

## Requirements Section Structure

### Heading and Anchor

Use a descriptive anchor that relates to the page:
```markdown
## Requirements [create-dashboard-requirements]
## Requirements [import-dashboard-requirements]
## Requirements [drilldowns-requirements]
```

### Content Format

**Single requirement:**
```markdown
## Requirements [edit-dashboard-requirements]

To edit a dashboard, you need the **All** privilege for the **Dashboard** feature in {{product.kibana}}.
```

**Multiple requirements:**
```markdown
## Requirements [drilldowns-requirements]

To add drilldowns to dashboard panels, you need:

* **All** privilege for the **Dashboard** feature in {{product.kibana}}.
* An existing dashboard with at least one panel that supports drilldowns.
* For dashboard drilldowns: A target dashboard to navigate to.
* For URL drilldowns: A URL template that can include dynamic variables from the clicked data.
```

**Requirements with explanation:**
```markdown
## Requirements [import-dashboard-requirements]

To import dashboards, you need:

* **All** privilege for the **Dashboard** and **Saved Objects** features in {{product.kibana}}.
* An NDJSON file containing the dashboard and its related objects.
* Access to **Stack Management** in {{product.kibana}}.
```

### Placement

**Always place Requirements section:**
1. After the H1 title
2. After the opening paragraph(s) that explain what the page covers
3. Before any procedural steps (H2 sections like "Create a dashboard")

**Good placement:**
```markdown
# Create a dashboard [create-dashboard]

Create a new dashboard in {{product.kibana}} to start visualizing and monitoring your data. Once created, you can add visualizations, configure interactive controls, and organize panels.

## Requirements [create-dashboard-requirements]

To create dashboards, you need:
* [Data indexed...]
* **Edit** permissions...

## Create a new dashboard [create-dashboard-steps]

1. Open the **Dashboards** page...
```

## Context-Specific Guidelines

### Tutorial Pages
- Include all prerequisites needed to complete the tutorial
- Link to setup instructions rather than explaining them inline
- Mention time estimates if the setup is complex

### How-To Pages
- Focus on immediate prerequisites for the specific task
- Assume basic feature access (don't list "access to Kibana")
- Include permissions and any special data/configuration needed

### Overview Pages
- Generally skip Requirements sections
- Overview pages explain features, they don't guide tasks
- Exception: If the entire feature area requires special setup

### Reference Pages
- Rarely need Requirements sections
- Reference documents features, not usage
- Exception: API reference might mention authentication requirements

## Privilege Types Reference

When listing privileges, use these exact formats:

**Kibana per-feature privilege levels:**
- **All** privilege - Full access (create, edit, delete)
- **Read** privilege - View existing items only
- **None** - No access to the feature

**Important:** Do not use "Create", "Edit", or "Delete" as privilege levels. These are not valid Kibana privilege names. Use **All** when users need to create or modify items.

**Feature-specific:**
- **Dashboard** feature
- **Saved Objects** feature
- **Visualize Library** feature
- **Data View** feature
- **Stack Management** access

**Examples:**
```markdown
✅ **All** privilege for the **Dashboard** feature in {{product.kibana}}
✅ **All** privilege for the **Dashboard** and **Saved Objects** features
✅ **Read** privilege for the **Dashboard** feature in {{product.kibana}}
```

## Examples from Dashboard Documentation

### Example 1: Multiple Prerequisites with Explanation
**File:** `building.md`

```markdown
## Requirements [dashboard-minimum-requirements]

To create or edit dashboards, you need:

* [Data indexed into {{product.elasticsearch}}](/manage-data/ingest.md) and a [data view](../find-and-organize/data-views.md). A data view is a subset of your {{product.elasticsearch}} data, and allows you to load the right data when building a visualization or exploring it.

  ::::{tip}
  If you don't have data at hand and still want to explore dashboards, you can import one of the [sample data sets](../../manage-data/ingest/sample-data.md) available.
  ::::

* **All** privilege for the **Dashboard** feature. If that's not the case, you might get a read-only indicator. A {{product.kibana}} administrator can [grant you the required privileges](../../deploy-manage/users-roles/kibana-privileges.md).
```

**Why this works:**
- Data + data views are real prerequisites
- Includes helpful tip about sample data
- Explains what happens without privileges
- Has explanation text that justifies H2 section

### Example 2: Specific Task Prerequisites
**File:** `add-controls.md`

```markdown
## Requirements [add-controls-requirements]

To add controls to a dashboard, you need:

* **All** privileges for the **Dashboard** feature in {{product.kibana}}.
* An existing dashboard open in **Edit** mode.
* A [data view](../find-and-organize/data-views.md) configured with fields available for filtering.
```

**Why this works:**
- Lists privilege needed
- Mentions dashboard must be in Edit mode (not obvious to newcomers)
- Data view requirement is specific and useful

### Example 3: Simple Single Requirement
**File:** `arrange-panels.md`

```markdown
## Requirements [arrange-panels-requirements]

To organize dashboard panels, you need **All** privileges for the **Dashboard** feature in {{product.kibana}}.
```

**Why this works:**
- Single clear requirement stated simply
- No bullet list needed for single item
- Could potentially be a paragraph instead, but page has other H2 sections

### Example 4: Distinguishing Privilege Levels
**File:** `duplicate-dashboards.md`

```markdown
## Requirements [duplicate-dashboard-requirements]

To duplicate a dashboard, you need:

* **Read** privilege for the source dashboard.
* **All** privilege for the **Dashboard** feature in {{product.kibana}}.
```

**Why this works:**
- Distinguishes Read vs All privilege (useful!)
- Makes clear you can duplicate dashboards you can only view
- Helps users understand privilege model

## Anti-Patterns to Avoid

### ❌ Anti-Pattern 1: Stating the Obvious
```markdown
## Requirements

To view a dashboard, you need:
* Access to {{product.kibana}}
* An existing dashboard to view
```

**Problem:** Both requirements are completely obvious from context.

### ❌ Anti-Pattern 2: Over-Structuring Simple Pages
```markdown
# Quick action page

This is a simple two-step procedure.

## Requirements [requirements]

You need Edit permissions.

## Steps [steps]

1. Click button.
2. Confirm.
```

**Problem:** Adding H2 for a single simple requirement over-structures a simple page. Use a paragraph instead.

### ❌ Anti-Pattern 3: Cutting Off Existing Content
```markdown
# Add controls

## Requirements

...

There are three types of controls:  ← This content is now orphaned!
```

**Problem:** The "three types of controls" was part of the intro but now appears to be part of Requirements section structure. Add proper H2 section for the types.

### ❌ Anti-Pattern 4: Generic System Requirements
```markdown
## Requirements

* {{product.elasticsearch}} and {{product.kibana}} must be installed
* You must have network access
* Your browser must support JavaScript
```

**Problem:** These are universal requirements for using Elastic Stack, not specific to this feature.

## Quality Checklist

Before adding a Requirements section, verify:

- [ ] At least one requirement is non-obvious from the page context
- [ ] Privileges are specific (All/Read/None) and mention the feature
- [ ] No obvious items like "an existing [thing]" on "Edit [thing]" pages
- [ ] No generic items like "access to Kibana" or "Elasticsearch must be running"
- [ ] Section placement is after intro, before procedures
- [ ] Format (H2 section vs paragraph) matches page structure
- [ ] Any explanatory text justifies using an H2 section
- [ ] Requirements help users succeed, not just check boxes
- [ ] Bullet list items that are complete sentences end with a period

## Related Instructions

- `@3-tasks/20-first-lines.instructions.md` - Overall page opening optimization
- `@3-tasks/page-opening.instructions.md` - Page opening structure
- `@2-syntax/frontmatter-structure.instructions.md` - Frontmatter requirements

