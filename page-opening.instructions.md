# Page Opening Instructions

Optimize the first 10 lines after frontmatter to maximize discoverability and provide immediate value to readers.

## Step 1: Classify the Documentation Type

Before applying any opening structure, first determine what type of documentation you're working with. This classification determines the entire opening structure.

### Documentation Types

1. **Tutorial (Learning-Oriented)**
   - Purpose: Help users learn fundamentals through practical experience
   - Goal: Enable users to learn by doing
   - Characteristics:
     - Step-by-step instructions from start to finish
     - Uses sample or example data
     - Focuses on "getting started" or "first time" experiences
     - Progressive skill building
     - Titles often include: "Get started with...", "Build your first...", "Introduction to..."
   - Examples: "Get started with Discover," "Build your first dashboard with Lens"

2. **How-To Guide (Goal-Oriented)**
   - Purpose: Solving a specific problem
   - Goal: Show users how to accomplish a task
   - Characteristics:
     - Focused on one specific task or problem
     - Assumes some prior knowledge
     - Action-oriented, direct steps
     - Titles use action verbs: "Configure...", "Set up...", "Troubleshoot...", "Create...", "Sort...", "Save..."
   - Examples: "Sort Discover results by relevance," "Save and reuse searches," "Configure alert rules"

3. **Reference (Information-Oriented)**
   - Purpose: Describing technical details
   - Goal: Provide accurate, complete information
   - Characteristics:
     - Describes features, APIs, settings, or components
     - Structured, consistent format
     - Focuses on "what it is" and "what it does"
     - Titles often use: "[Feature] settings," "[API] reference," "[Component] options"
   - Examples: "Discover interface reference," "API keys settings," "Elasticsearch Query DSL reference"

4. **Explanation (Understanding-Oriented)**
   - Purpose: Clarifying and illuminating concepts
   - Goal: Deepen understanding
   - Characteristics:
     - Explores "why" and "how it works"
     - Provides context and background
     - Discusses alternatives and tradeoffs
     - Titles often include: "How [feature] works," "Understanding...," "[Feature] architecture"
   - Examples: "How Elasticsearch performs distributed search," "Understanding index lifecycle management"

### How to Classify

Ask these questions:

1. **Does it teach a beginner through a complete journey?** → Tutorial
2. **Does it solve one specific problem or task?** → How-To Guide
3. **Does it document features, APIs, or settings?** → Reference
4. **Does it explain concepts, architecture, or reasoning?** → Explanation

Many pages are **hybrids** (for example, Reference + How-To examples). Identify the primary purpose and apply that structure, then adapt as needed.

## Step 2: H1 Title Requirements

The H1 (first heading) must:

1. **Be discoverable**: Use clear, searchable terms that match user intent
   - Include the feature/tool name explicitly (Discover, Kibana, Elasticsearch, Lens, etc.)
   - Add context phrases like "in [product]", "with [tool]", "for [feature]"
   - Use common terminology, not internal jargon
   - Good: "Create visualizations in Lens", "Search and filter data in Discover"
   - Bad: "Visualization creation" or "Using the viz tool" or just "Search and filter"

2. **Be specific and actionable**: Clearly indicate what the page covers
   - Tutorials: "Get started with [feature]" or "Build [something] with [tool]"
   - How-to guides: Start with action verbs: "Configure", "Set up", "Troubleshoot", "Monitor"
   - Reference: Use descriptive nouns: "[Feature] settings", "[API] reference", "[Component] configuration options"
   - Explanation: Conceptual phrases: "How [feature] works", "Understanding [concept]", "[Feature] architecture"

3. **Match search queries**: Think about how users would search for this content
   - Include both the action and the object (for example, "Manage API keys" not only "API keys")
   - Include the product/tool context (for example, "Manage API keys in Kibana" not only "Manage API keys")
   - For troubleshooting: Include the symptom or error ("Fix connection timeout errors")

4. **Consider navigation_title in frontmatter**: If H1 is long (>50 characters), add a shorter navigation_title to frontmatter
   - Example:
     ```yaml
     ---
     navigation_title: "Configure alerts"
     ---
     # Configure alerting rules for anomaly detection in machine learning jobs
     ```

## Step 3: Inline `applies_to` Syntax (CRITICAL)

When content within a page applies to specific products, versions, or deployment types, use inline `applies_to` directives.

### Inline Syntax Rules

**CRITICAL**: When using inline `applies_to` syntax, you can specify multiple values for the SAME key, but NOT multiple keys in a single directive.

✅ **CORRECT - Multiple keys using separate directives:**
```markdown
{applies_to}`stack: preview 9.1` {applies_to}`serverless: preview`
```

✅ **CORRECT - Multiple values for the same key:**
```markdown
{applies_to}`stack: preview 9.1, ga 9.2`
```

✅ **CORRECT - Single key with single value:**
```markdown
{applies_to}`stack: preview 9.1`
```

❌ **INCORRECT - Multiple keys in single directive:**
```markdown
{applies_to}`stack: preview 9.1, serverless: preview`
```

### Common Use Cases

**Feature available in both Stack and Serverless (different states):**
```markdown
* **Scheduled exports**: {applies_to}`stack: preview 9.1` {applies_to}`serverless: preview` Set up recurring tasks
```

**Stack-only prerequisite:**
```markdown
* {applies_to}`stack: ga` API key or user credentials with reporting permissions
```

**Feature with version progression:**
```markdown
{applies_to}`stack: preview 9.1, ga 9.2` This feature became generally available in version 9.2.
```

## Step 4: Jinja2 Substitutes (CRITICAL)

**ALWAYS use Jinja2 substitutes for common terms**. This is mandatory and will be caught by linting. Never write product names, feature names, or common terms directly.

### Common Required Substitutes

**Products and Components:**
- `{{product.kibana}}` instead of "Kibana"
- `{{product.elasticsearch}}` instead of "Elasticsearch"
- `{{product.logstash}}` instead of "Logstash"
- `{{product.beats}}` instead of "Beats"
- `{{product.fleet}}` instead of "Fleet"
- `{{product.elastic-agent}}` instead of "Elastic Agent"
- `{{product.elastic-stack}}` instead of "Elastic Stack"
- `{{product.metricbeat}}` instead of "Metricbeat"
- `{{product.painless}}` instead of "Painless"
- `{{product.observability}}` instead of "Elastic Observability"
- `{{product.security}}` instead of "Elastic Security"
- `{{product.apm}}` instead of "APM"
- `{{product.filebeat}}` instead of "Filebeat"
- `{{product.heartbeat}}` instead of "Heartbeat"
- `{{product.auditbeat}}` instead of "Auditbeat"
- `{{product.packetbeat}}` instead of "Packetbeat"
- `{{product.winlogbeat}}` instead of "Winlogbeat"
- `{{ecloud}}` instead of "Elastic Cloud"

**Features and UI:**
- `{{data-source}}` instead of "data view" (singular)
- `{{data-sources}}` instead of "data views" (plural)
- `{{data-source-cap}}` instead of "Data view" (capitalized singular)
- `{{data-sources-cap}}` instead of "Data views" (capitalized plural)
- `{{esql}}` instead of "ES|QL" or "ESQL"
- `{{ems}}` instead of "Elastic Maps Service"
- `{{ems-init}}` instead of "EMS"
- `{{stack-manage-app}}` instead of "Stack Management"
- `{{manage-app}}` instead of "Management"
- `{{saved-objects-app}}` instead of "Saved Objects"
- `{{reports-app}}` instead of "Reports"
- `{{data-viz}}` instead of "Data Visualizer"
- `{{transform}}` instead of "transform" (when referring to transforms feature)
- `{{transforms}}` instead of "transforms" (plural)
- `{{stack-security-features}}` instead of "Elastic Stack security features"

### Critical Workflow

**Run linting IMMEDIATELY after modifying each file or small batch (3-5 files):**

1. Modify the opening section (H1 + first 10-15 lines of actual content)
2. **IMMEDIATELY run linting on that specific file or batch**
3. Fix ALL substitute errors in any content you modified or that appears in the opening section
4. Only then move to the next file

**Do NOT:**
- Wait until all files are done to check linting
- Only fix errors in the main paragraph while ignoring note blocks, warnings, or other elements in the opening
- Skip errors that seem "minor" or outside your main changes

**Scope of fixes:** If you touch the opening section, you must fix ALL substitute/linting errors in:
- The main opening paragraph
- Any note/warning/tip/important blocks in the opening
- Any lists or bullet points in the opening
- Anything within the first ~15 lines of actual content after frontmatter

The "first 10 lines after frontmatter" includes ALL content types (paragraphs, notes, lists, etc.), not just the main paragraph.

### How to Check Substitutes

1. **After making any changes, ALWAYS run linting:**
   ```bash
   read_lints tool on the specific files you modified
   ```

2. **Look for "Use substitute..." errors** - These indicate you missed using a Jinja2 substitute

3. **Fix ALL substitute errors** before considering the work complete

### Where to Find Complete List

The complete list of available substitutes can be found in the build configuration files. Common patterns:
- Product names use `{{product.name}}`
- Features and apps use short codes like `{{kib}}` or `{{es}}`
- UI components often have specific substitutes like `{{data-source}}`

**Critical:** Never skip this step. Using direct names instead of substitutes will fail CI/CD pipelines and cause build errors.

## Step 5: Vale Linting Compliance

All content must comply with Vale linting rules. The Elastic style rules are located at platform-specific paths:

**macOS:**
- `~/Library/Application Support/vale/.vale.ini` - Vale configuration file
- `~/Library/Application Support/vale/styles/Elastic/` - Elastic style rules

**Linux:**
- `~/.config/vale/.vale.ini` - Vale configuration file
- `~/.local/share/vale/styles/Elastic/` - Elastic style rules

**Windows:**
- `%LOCALAPPDATA%\vale\.vale.ini` - Vale configuration file
- `%LOCALAPPDATA%\vale\styles\Elastic\` - Elastic style rules

**Important:** If you don't have these files at the specified locations, you must install the Elastic Vale rules first. Visit [https://github.com/elastic/vale-rules](https://github.com/elastic/vale-rules) for installation instructions.

**Key style rules to be aware of:**
- Review `Elastic.WordChoice.yml` for preferred terminology (e.g., "refer to" not "see", "run" not "execute")
- Review `Elastic.Latinisms.yml` to avoid Latin abbreviations (e.g., "for example" not "e.g.")
- Review `Elastic.DontUse.yml` for forbidden words (e.g., avoid "just", "please", "simply")
- Review `Elastic.Wordiness.yml` for concise alternatives (e.g., "to" not "in order to")
- Review `Elastic.Passive.yml` to prefer active voice over passive constructions
- Review `Elastic.EmDashes.yml` to avoid em dashes (use periods, commas, or restructure sentences)

## Step 6: Introductory Content (Lines 2-10)

**Important Guidelines:**
- **Do not repeat the frontmatter description** - The opening should provide fresh context and value, not echo what's already in the description field
- **Avoid redundant prerequisites sections** - Don't add a Prerequisites section if the page already has an "Enable this feature", "Requirements", or similar section appearing early (within first 40 lines)

Tailor the opening based on documentation type:

### For Tutorials (Learning-Oriented)

**Lines 2-4**: Set expectations and learning outcomes
- Focus on what the user will learn and accomplish (not what you'll "teach" them)
- State the fundamentals or workflows they'll explore
- **Only include estimated time if you have actually tested/timed it** - Don't guess or estimate. If unknown, omit it entirely
- **Do not emphasize sample data in the introduction** - It's fine to mention in prerequisites, but the intro should focus on the learning journey, not data requirements
- Users are welcome to use their own data
- Example:
  ```markdown
  In this tutorial, you'll learn the fundamentals of creating dashboards. You'll explore how to 
  add visualizations, apply filters, and share your work with your team. By the end, you'll 
  understand the core workflows for building effective dashboards.
  ```

**Lines 5-10**: Prerequisites and context
- List required prerequisites (system access, data, prior knowledge)
- Sample data can be mentioned here as an option alongside user's own data
- Provide context about why this matters
- Link to setup/preparation steps if needed

### For How-To Guides (Goal-Oriented)

**Lines 2-4**: Problem statement and solution overview
- Briefly state the problem or goal
- Indicate the approach or key steps
- Example:
  ```markdown
  To enable anomaly detection for your data, you need to create a machine learning job.
  This guide shows you how to configure detection rules, set bucket spans, and start the job.
  ```

**Lines 5-7**: Technical summary (for advanced users)
- Add technical summaries to help experienced users quickly understand the workflow
- Use the label "**Technical summary**:" (not "Quick summary for advanced users")

**When to include a technical summary:**
- **Configuration tasks**: Guides that require editing configuration files (kibana.yml, elasticsearch.yml)
- **Scripting or coding**: Tasks involving Painless scripts, API calls, or custom code
- **Multi-step workflows**: Complex procedures with 5+ steps across different UIs or systems
- **Advanced features**: Features requiring special setup or technical knowledge
- **Troubleshooting**: Diagnostic procedures with multiple investigation paths

**What to include in the summary:**
- Key configuration settings with exact names (for example, `data.search.sessions.enabled: true`)
- Essential commands or API calls
- The main UI path or workflow (for example, "From Discover, select Alerts > Create rule")
- Where settings are stored or how they work (for example, "stored in data view definition, computed at query time")

**Examples:**

*For configuration tasks:*
```markdown
**Technical summary**: Enable by setting `data.search.sessions.enabled: true` in `kibana.yml`. 
From **Discover** or **Dashboards**, click **Send to background** to run long queries asynchronously. 
Monitor status and restore results using the background searches toolbar button.
```

*For scripting tasks:*
```markdown
**Technical summary**: In **Discover**, click **Add a field** from the fields sidebar, select the 
field type, write a Painless script using `emit(value)` to compute the field value from source data, 
and save to the data view. Runtime fields are stored in the data view definition and computed at 
query time.
```

*For multi-step workflows:*
```markdown
**Technical summary**: From **Discover** with your query configured, select **Alerts > Create search 
threshold rule**, configure threshold conditions and time window, select a connector (email, Slack, 
PagerDuty, webhook), and save the rule. Manage rules in **Stack Management > Rules**.
```

*For troubleshooting:*
```markdown
**Technical summary**: Check `GET _nodes/stats` for hot threads, review slow logs at 
`GET _settings/index.search.slowlog`, and examine GC patterns in monitoring. Common 
fixes: adjust `indices.query.bool.max_clause_count`, optimize mappings, or increase 
heap size.
```

**Lines 8-10**: Prerequisites and important notes
- List requirements (permissions, version, dependencies)
- Add warnings about potential impacts
- Link to related reference documentation

### For Reference Documentation (Information-Oriented)

**Lines 2-5**: Concise description of what's documented
- Define the feature, API, or component
- State its primary purpose
- Example:
  ```markdown
  API keys provide secure, token-based authentication for applications accessing Elasticsearch.
  Use API keys instead of usernames and passwords when integrating external applications.
  You can create, manage, and revoke API keys through the Stack Management UI or the API.
  ```

**Lines 6-10**: Structure overview and navigation help
- List the main sections or categories covered
- Link to related reference pages
- Point to how-to guides for common tasks

### For Explanation Documentation (Understanding-Oriented)

**Lines 2-5**: Establish context and scope
- Explain the broader context or problem space
- State what concepts will be covered
- Example:
  ```markdown
  Index lifecycle management automates the management of indices as they age.
  Understanding lifecycle phases, policies, and transitions helps you optimize 
  storage costs and query performance for time-series data.
  ```

**Lines 6-10**: Set up the explanation structure
- Provide a brief overview of key concepts
- Explain how concepts relate to each other
- Link to tutorials or how-to guides for practical application

## General Guidelines

1. **Front-load important information**: Put the most critical details in the first 3-4 lines
2. **Use complete sentences**: Avoid bullet-point style in opening paragraphs
3. **Be concise**: Each sentence should add value; remove filler words
4. **Link strategically**: Only link to essential prerequisites or directly related content
5. **Avoid redundancy**: 
   - Don't repeat the H1 title verbatim in the first sentence
   - Don't repeat the frontmatter description in the opening paragraph
6. **Write for scanning**: Use bold for key terms on first mention
7. **Consider SEO**: Naturally include related search terms in the opening paragraph
8. **Comply with Vale linting**: Follow all Elastic style rules (see Step 5 above)
9. **Use correct inline `applies_to` syntax**: Never combine multiple keys in a single directive (see Step 3 above)
10. **Avoid specific counts before lists**: Use generic terms ("several", "multiple", "various") instead of specific numbers ("three", "five", "two") when introducing lists. This makes content more maintainable when items are added or removed.
    - Good: "Several approaches are available:", "Multiple options include:", "Various methods can be used:"
    - Bad: "Three approaches are available:", "Five options include:", "Two methods can be used:"

## Quality Checklist

- [ ] Documentation type correctly identified (Tutorial, How-To, Reference, or Explanation)
- [ ] H1 title is clear, specific, and searchable
- [ ] **ALL Jinja2 substitutes used correctly ({{kib}}, {{es}}, {{data-source}}, etc.) - CHECK LINTING**
- [ ] First paragraph (lines 2-4) does NOT repeat the frontmatter description
- [ ] First paragraph immediately conveys purpose and value
- [ ] Documentation type is clear from the structure and tone
- [ ] **For How-To guides**: Technical summary added if task involves configuration, scripting, multi-step workflows, or advanced features
- [ ] Advanced users can quickly assess relevance (especially for how-tos with technical summaries)
- [ ] Prerequisites are stated early (lines 5-10) OR page already has enable/requirements section
- [ ] No marketing language or excessive enthusiasm
- [ ] Links to related content are relevant and necessary
- [ ] Content is accessible to the target audience (beginners vs. advanced)
- [ ] All Vale linting rules followed (word choice, no Latin terms, active voice, no forbidden words)
- [ ] **Linting has been run and ALL errors in modified sections have been fixed**
- [ ] No specific numbers used before lists (use "several", "multiple", "various" instead)

## Examples

### Good Tutorial Opening
```markdown
# Build your first search experience with Elasticsearch

In this tutorial, you'll learn the fundamentals of building search applications with Elasticsearch. 
You'll explore how to create indices, add documents, and run queries using the Query DSL. By the 
end, you'll understand the core workflows for implementing full-text search.

**Prerequisites:**

- Access to an Elasticsearch cluster (version 8.0 or later)
- Basic knowledge of REST APIs and JSON
- Sample data provided, or you can use your own documents
```

### Good How-To Opening with Technical Summary
```markdown
# Troubleshoot high CPU usage in Elasticsearch nodes

High CPU usage can indicate indexing bottlenecks, complex queries, or garbage collection issues.
This guide helps you diagnose the root cause and apply appropriate solutions.

**Technical summary**: Check `GET _nodes/stats` for hot threads, review slow logs at 
`GET _settings/index.search.slowlog`, and examine GC patterns in monitoring. Common 
fixes: adjust `indices.query.bool.max_clause_count`, optimize mappings, or increase 
heap size.

To diagnose and resolve high CPU usage:
```

### Good Reference Opening
```markdown
# Elasticsearch Query DSL reference

The Query DSL (Domain Specific Language) is a JSON-based language for defining searches 
in Elasticsearch. It provides a comprehensive set of query and filter options for 
retrieving precisely the documents you need.

This reference covers:
- Full-text queries for analyzed text fields
- Term-level queries for exact matches
- Compound queries that combine multiple queries
- Specialized queries for geo, shape, and ML data
```

### Good Explanation Opening
```markdown
# How Elasticsearch performs distributed search

Elasticsearch distributes search requests across multiple shards and nodes to achieve 
speed and scalability. Understanding the query and fetch phases helps you optimize 
search performance and troubleshoot slow queries.

When you execute a search, Elasticsearch coordinates the request across all relevant 
shards, merges results, and returns them to the client. This distributed model enables 
horizontal scaling but introduces complexity in scoring, sorting, and aggregation.
```

## Implementation Notes

- Review H1 titles during content audits for search optimization
- Test discoverability by searching for pages using common user queries
- For pages with poor engagement, revise the opening to better set expectations
- Use analytics to identify pages with high bounce rates and improve their openings

