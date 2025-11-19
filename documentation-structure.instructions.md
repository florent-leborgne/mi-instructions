# Documentation Structure Instructions

Guide for organizing documentation content following the following Documentation System principles: Tutorials, How-To Guides, Reference, and Explanation.

## Content Type Definitions

### 1. Tutorials (Learning-Oriented)
**Purpose**: Enable newcomers to get started and accomplish something meaningful

**Characteristics**:
- Takes user by the hand through a complete project
- Focused on learning by doing, not learning about
- Has a clear beginning and end with visible results
- Repeatable with predictable outcomes
- Appropriate for beginners

**When to create**: When introducing a new feature, solution, or significant capability

### 2. How-To Guides (Goal-Oriented)
**Purpose**: Show how to solve a specific real-world problem

**Characteristics**:
- Series of steps to achieve a particular goal
- Assumes some knowledge/context
- Focused on practical results
- Addresses common use cases or problems
- May be about troubleshooting

**When to create**: When users need to accomplish specific tasks or solve known problems

### 3. Reference (Information-Oriented)
**Purpose**: Provide accurate, complete technical information

**Characteristics**:
- Dry, precise descriptions
- Comprehensive coverage of APIs, settings, commands
- Structured consistently (alphabetically, logically grouped)
- Factual, no opinions or recommendations
- Easy to scan and search

**When to create**: For APIs, configuration options, commands, settings, data types

### 4. Explanation and overviews (Understanding-Oriented)
**Purpose**: Clarify and illuminate concepts, design decisions, and context

**Characteristics**:
- Discusses topics discursively
- Provides context and background
- Explains why things are the way they are
- Makes connections between concepts
- Informs about value
- Explores alternatives and trade-offs

**When to create**: For architectural concepts, design patterns, complex features

## Organizing Content Within Each Type

### Tutorial Structure

1. **Introduction** (see @page-opening.instructions.md)
   - What you'll build/accomplish
   - Learning objectives
   - Time estimate
   - Prerequisites

2. **Setup/Preparation**
   - Required access, data, or tools
   - Initial configuration
   - Link to prerequisites rather than explaining them

3. **Step-by-step Instructions** (numbered)
   - Each step accomplishes something visible
   - Explain what to do, not what's happening (minimal theory)
   - Show expected results after each major step
   - Use exact commands, values, and UI paths

4. **Verification**
   - How to confirm success
   - What the end result looks like

5. **Next Steps**
   - Related tutorials for continued learning
   - How-to guides for extending what they built
   - Explanation docs for deeper understanding

**Tutorial Guidelines**:
- Keep scope narrow and completable in one session
- Don't branch into "you could also..." alternatives
- Avoid explanations longer than 2-3 sentences
- Don't link away from the tutorial flow unnecessarily

### How-To Guide Structure

1. **Introduction** (see @page-opening.instructions.md)
   - Problem or goal statement
   - Brief solution overview
   - Technical summary for advanced users (nice to have when it's 2-3 sentences, but optional)
   - Prerequisites

2. **Steps or Approach**
   - Can be numbered steps or logical sections
   - Focus on the specific goal, ignore tangential details
   - Include necessary context but link to reference for complete details
   - Show alternative approaches if multiple valid solutions exist
   - When most steps involve perforing several actions (that means more for meta-tasks), use the stepper component (`:::::{stepper}`) to start with a recipe-style section with deep-dive, detailed procedures for each step laid out in different sections.

3. **Verification/Testing**
   - How to confirm the solution works
   - Common issues and fixes

4. **Related Information**
   - Related how-to guides
   - Reference documentation
   - Relevant explanations

**How-To Guidelines**:
- Start with the most common/recommended approach
- Be opinionated when appropriate (recommend best practices)
- One guide = one goal (don't combine multiple objectives)
- Include troubleshooting within the guide
- Link to reference for parameter details

### Reference Structure

1. **Introduction** (see @page-opening.instructions.md)
   - What is being documented
   - Primary purpose
   - Structure overview

2. **Organized Information**
   - Grouped logically (by category, function) or alphabetically
   - Consistent formatting for each entry
   - Parameters, options, fields with:
     - Type (string, integer, boolean, etc.)
     - Required/optional
     - Default value
     - Valid values or constraints
     - Brief description

3. **Examples** (if appropriate)
   - Show syntax/usage without explaining how to choose
   - Multiple examples for complex items

4. **Related References**
   - Link to related APIs, settings, commands

**Reference Guidelines**:
- Be complete and accurate (most important qualities)
- Use consistent structure throughout
- Avoid explaining when to use something (that's how-to or explanation)
- Include version information when features changed
- Make scannable with clear headings and formatting

### Explanation Structure

1. **Introduction** (see @page-opening.instructions.md)
   - Establish context
   - State what concepts are covered
   - Explain why this matters

2. **Conceptual Development**
   - Build understanding progressively
   - Explore the topic from multiple angles
   - Discuss design decisions and trade-offs
   - Make connections to related concepts
   - Use analogies and diagrams

3. **Implications and Applications**
   - How this affects usage or architecture
   - When to apply different approaches
   - Real-world considerations

4. **Related Content**
   - Tutorials that apply these concepts
   - How-to guides for practical tasks
   - Reference for technical details

**Explanation Guidelines**:
- Can be longer and more discursive
- Appropriate to discuss history and evolution
- Explore alternatives and why current approach was chosen
- Connect to user's mental models and prior knowledge
- Don't include step-by-step instructions (link to how-to instead)

## Page Scope Guidelines

### Keep Pages Focused

**One page should cover**:
- Tutorials: One complete, achievable project
- How-to: One specific goal or problem
- Reference: One API, command set, or configuration area
- Explanation: One concept or closely related set of concepts
- For advanced cases that don't require multiple pages and remain short, it's ok to combine explanation, how-to and reference content on the same page.

**Avoid**:
- Mega-pages that mix multiple concepts or tasks
- Duplicating content across pages
- Pages that are just collections of links

### When to Split Pages

Split when:
- Content exceeds 500 lines or 10-15 major sections and page serves multiple content types (e.g., both how-to and reference) at the same time. Multiple content types are ok for short pages that are super focused on a specific feature.
- Multiple distinct tasks/concepts are covered
- Different use cases that don't overlap

Keep together when:
- Steps/concepts are tightly coupled
- Splitting would require extensive cross-referencing
- Content is naturally sequential
- Individual pieces lack sufficient context alone

### When to Group Pages Under Intermediate Pages

When a section has more than 5-6 direct child pages, group content under intermediate pages:

**Create intermediate grouping pages when:**
- You have more than 5-6 direct child pages
- You can group at least 3 pages under a common category
- The grouping creates a clearer learning progression

**Typical intermediate pages:**
- **Advanced features** - For advanced how-to guides, deep explanations, and specialized features
- **Reference** - For API docs, settings, commands, and field references when there are many
- **Tutorials** - For multiple getting-started guides when needed

**Naming convention for intermediate pages:**
- Use descriptive, feature-specific names: `[feature]-advanced-guides.md`, `[feature]-reference.md`, `[feature]-tutorials.md`
- Avoid generic names like `advanced.md` or `reference.md` that lack context
- Examples: `discover-advanced-guides.md`, `ml-reference.md`, `apm-tutorials.md`

**Example structure:**
```yaml
- file: feature.md
  children:
    - file: feature/feature-get-started.md         # Tutorial
    - file: feature/common-task-1.md               # Common how-to
    - file: feature/common-task-2.md               # Common how-to
    - file: feature/common-task-3.md               # Common how-to
    - file: feature/feature-advanced-guides.md     # Intermediate grouping page
      children:
        - file: feature/advanced-task-1.md
        - file: feature/advanced-task-2.md
        - file: feature/explanation.md
        - file: feature/reference-1.md
        - file: feature/reference-2.md
```

This keeps the top level clean with 4-5 pages while organizing 9 pages under "Advanced".

## Organizing Page Sequences

### Within a Section/Directory

1. **Start with overview/index page**
   - Explain the feature/area broadly (explanation)
   - Link to getting started (tutorial)
   - Link to common tasks (how-to)
   - Link to reference

2. **Progressive learning path**
   - Tutorial(s) first: "Get started with..."
   - Common how-to guides: "Create...", "Configure...", "Monitor..."
   - Advanced how-to guides: "Optimize...", "Troubleshoot...", "Customize..."
   - Reference documentation
   - Deep explanation documents

3. **Group advanced content for complex features**
   - When a section has more than 5-6 direct child pages, group advanced topics under an intermediate page
   - Create an "advanced" intermediate page in the TOC for:
     - Advanced how-to guides (optimization, customization, edge cases)
     - Deep technical explanations
     - Specialized reference material
   - Requires at least 3 pages to justify grouping
   - Benefits: Keeps main section focused on general understanding and common tasks (4-5 direct children max)
   - Users can discover advanced content when ready

4. **Use clear naming conventions**
   - Tutorials: `[feature]-tutorial.md` or `get-started-with-[feature].md`
   - How-to: Action verbs: `create-*.md`, `configure-*.md`, `troubleshoot-*.md`
   - Reference: Noun phrases: `[feature]-api.md`, `[feature]-settings.md`
   - Explanation: Conceptual: `[feature]-architecture.md`, `how-[feature]-works.md`
   - Intermediate grouping pages: `[feature]-advanced-guides.md`, `[feature]-reference.md`, `[feature]-tutorials.md`
   - If you rename files or remove files, it's important to edit the @redirects.yml file accordingly and to update existing references and links to these files that exist in the project.

### In toc.yml Files

Organize table of contents to support user journeys:

```yaml
# Example structure
- label: "Discover"
  items:
    - label: "Overview"  # Explanation
      href: discover.md
    - label: "Get started with Discover"  # Tutorial
      href: discover/discover-get-started.md
    - label: "Explore your data"  # How-to
      href: discover/explore-data.md
    - label: "Save searches"  # How-to
      href: discover/save-search.md
    - label: "Field statistics"  # Reference
      href: discover/field-statistics.md
```

### Cross-Referencing Between Types

**From Tutorials**:
- Link to explanations for "learn more about concepts"
- Link to how-tos for "next, you can..."
- Minimize reference links (include necessary info inline)

**From How-To Guides**:
- Link to reference for complete parameter details
- Link to explanations for understanding decisions
- Link to tutorials for comprehensive learning
- Link to related how-tos for alternative approaches

**From Reference**:
- Link to how-tos for usage examples
- Link to explanations for conceptual overview
- Keep cross-references minimal (reference should stand alone)

**From Explanation**:
- Link to tutorials for hands-on practice
- Link to how-tos for specific implementations
- Link to reference for technical specifics
- Explanation is most "linky" content type

## Content Distribution Guidelines

### Typical Section Composition

For a complete feature area, aim for:
- **1 overview/explanation page**: Sets context
- **1-2 tutorials**: Gets users started
- **5-10+ how-to guides**: Covers common tasks and problems
  - Complex or mature features may need many more how-to pages
  - This is natural and expected for well-documented features
- **1-3+ reference pages**: Documents APIs, settings, commands
  - Reference documentation can be long and detailed
  - Complex features may require multiple reference pages
- **0-2 deep explanation pages**: For complex concepts/architecture

**Note**: The numbers above are starting points, not limits. Complex features naturally require more comprehensive documentation.

### Red Flags

**Too many tutorials**: Should be 1-2 per major feature area; more suggests topics are too granular

**Missing tutorial**: Even feature areas with many how-tos need at least one tutorial for newcomers

**Only reference**: Users can't learn to use it effectively; add tutorials and how-tos

**Mixing content types in one page**: Split into appropriate types

**Circular references**: Indicates unclear scope or missing content

## Quality Checklist

- [ ] Each page has a clear content type (tutorial, how-to, reference, explanation) or is focused and short enough on an advanced case to combine multiple types
- [ ] Page titles reflect content type and scope
- [ ] Page scope is focused on one project/goal/concept/area
- [ ] Pages in sequence follow a logical learning progression
- [ ] Cross-references are purposeful and appropriate
- [ ] No duplicate content across pages
- [ ] All four content types are represented for complete feature coverage
- [ ] Navigation (toc.yml) reflects logical user journeys
- [ ] Prerequisites and relationships between pages are clear

## Implementation Strategy

### For New Feature Documentation

1. Start with one explanation page (overview)
2. Create one tutorial (getting started)
3. Add how-to guides for top 3-5 use cases
4. Add reference as needed
5. Add deeper explanations if concepts are complex

### For Existing Documentation Audit

**Key Principle**: Focus on moving and assembling existing content rather than rewriting everything. This minimizes risks of introducing errors, hallucinations, or losing valuable existing information.

1. Identify each page's primary content type
2. Flag pages mixing multiple types
3. Check for missing types (especially tutorials and explanations)
4. Review page scope (too broad or too narrow)
5. Extract and move content sections to appropriate pages (don't rewrite)
6. Verify cross-references support user journeys
7. Reorganize toc.yml if needed for better flow

**When auditing**:
- Preserve existing working content whenever possible
- Move sections between pages rather than recreating them
- Only rewrite when content is outdated, incorrect, or unclear
- Maintain existing examples, commands, and technical details

### For Refactoring Large Pages

**Key Principle**: Move content sections to new pages rather than rewriting from scratch.

1. Identify distinct sections within the page
2. Map each section to a content type
3. Extract each type into appropriately named pages (preserve original content)
4. Create or update index/overview page
5. Update toc.yml with logical sequence
6. Add navigation_title to frontmatter if needed
7. Set up appropriate cross-references
8. Only edit content to fix outdated information or improve clarity

## Examples of Well-Structured Documentation Areas

### Good Example: Discover Feature with Grouping

```
discover.md                              # Overview (explanation)
discover/
  discover-get-started.md                # Tutorial
  try-esql.md                            # Tutorial/How-to
  search-and-filter.md                   # How-to (common)
  document-explorer.md                   # How-to (common)
  save-open-search.md                    # How-to (common)
  discover-advanced-guides.md            # Intermediate grouping page
    compare-documents.md                 # How-to (advanced)
    add-fields-to-data-views.md          # How-to (advanced)
    work-with-tabs.md                    # How-to (advanced)
    context-aware-discover.md            # Explanation
    background-search.md                 # How-to (advanced)
    generate-alerts-from-discover.md     # How-to (advanced)
    show-field-statistics.md             # Reference
    run-pattern-analysis-discover.md     # Reference
    discover-search-for-relevance.md     # Reference
```

This structure keeps 6 direct children (including the grouping page) while organizing 9 pages under "Advanced".

Note the descriptive filename `discover-advanced-guides.md` rather than just `advanced.md`, making it clear which feature it belongs to.

### Good Example: API Keys

```
api-keys.md                           # Overview (explanation)
api-keys/
  create-api-key.md                   # How-to
  manage-api-keys.md                  # How-to
  api-key-security.md                 # Explanation
  api-keys-api.md                     # Reference
```

### Good Example: Complex Feature with Advanced Content

```
machine-learning.md                   # Overview (explanation)
machine-learning/
  get-started.md                      # Tutorial
  anomaly-detection.md                # How-to
  forecasting.md                      # How-to
  data-frame-analytics.md             # How-to
  model-management.md                 # How-to
  ml-nodes.md                         # Reference
  advanced/
    custom-rules.md                   # Advanced how-to
    model-snapshots.md                # Advanced how-to
    performance-tuning.md             # Advanced how-to
    ml-architecture.md                # Deep explanation
```


