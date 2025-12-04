# Elastic Documentation Style Guide

This guide covers voice, tone, grammar, accessibility, and SEO requirements for Elastic documentation.

## Core Principles

### Voice and Tone

- **Voice**: Friendly, helpful, and human
- **Tone**: Conversational and direct
- **Address the user directly**: Use "you" and "your"
- **Use contractions**: Use `don't`, `it's`, `you're` to create a friendly tone. Be consistent
- **Avoid passive voice**: Write in the active voice
  - **Bad**: *It is recommended that...*
  - **Good**: *We recommend that you...*

### Accessibility and Inclusivity

This is **NON-NEGOTIABLE**. All content **MUST** be accessible and inclusive.

#### Alternative Text

**ALL** images, icons, and media files **MUST** have descriptive `alt` text.

#### Meaningful Links

Link text **MUST** be descriptive of the destination. **NEVER** use "click here" or "read more".

**Bad**: Click [here](link) for more information.

**Good**: Refer to the [installation guide](link) for detailed steps.

#### Plain Language

- Use simple words and short sentences
- Avoid jargon where possible
- Define technical terms on first use
- **Spell out acronyms on first use** with the acronym in parentheses, then use the acronym thereafter
  - **First use**: "Elasticsearch Query Language ({{esql}})"
  - **Subsequent uses**: "{{esql}}"
  - **Exception**: Well-known acronyms like API, URL, HTTP don't need to be spelled out

#### No Directional Language

**NEVER** use words like *above*, *below*, *left*, or *right*. Refer to content by its name or type.

**Bad**: See the image above

**Good**: See the following screenshot, refer to the **Save** button

#### Gender-Neutral Language

- Use "they/their" instead of gendered pronouns
- Address the user as "you"

#### Avoid Violent or Ableist Terms

**DO NOT** use words like:
- `kill` → use `stop` or `end`
- `execute` → use `run`
- `abort` → use `cancel`
- `invalid` → use `not valid`
- `hack` → use `workaround`

## Grammar and Spelling

### Language

**ALWAYS** use American English:
- `-ize` not `-ise` (organize, not organise)
- `-or` not `-our` (color, not colour)
- `-ense` not `-ence` (defense, not defence)

### Tense

**ALWAYS** use the present tense.

**Bad**: You will see the results

**Good**: You see the results, The dashboard displays the results

### Punctuation

**ALWAYS** use the Oxford comma (serial comma).

**Good**: Configure the settings for API keys, SSL certificates, and timeouts.

**Bad**: Configure the settings for API keys, SSL certificates and timeouts.

### Bullet List Punctuation

**ALWAYS** end bullet list items that are complete sentences with a period (or appropriate punctuation).

**Good**:
- Configure the settings before deploying.
- You can also use the API to manage resources.
- Run the command from the project root directory.

**Bad**:
- Configure the settings before deploying
- You can also use the API to manage resources
- Run the command from the project root directory

**Note:** Fragment list items (incomplete sentences) do not require ending punctuation:
- API keys
- SSL certificates
- Timeout settings

## Vale Linting Compliance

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

### Key Vale Style Rules

- **`Elastic.WordChoice.yml`**: Preferred terminology (e.g., "refer to" not "see", "run" not "execute")
- **`Elastic.Latinisms.yml`**: Avoid Latin abbreviations (e.g., "for example" not "e.g.")
- **`Elastic.DontUse.yml`**: Forbidden words (e.g., avoid "just", "please", "simply")
- **`Elastic.Wordiness.yml`**: Concise alternatives (e.g., "to" not "in order to")
- **`Elastic.Passive.yml`**: Prefer active voice over passive constructions
- **`Elastic.EmDashes.yml`**: Avoid em dashes (use periods, commas, or restructure sentences)

### Linting Workflow

1. Make changes to documentation
2. **IMMEDIATELY** run linting on modified files
3. Fix ALL errors before continuing
4. Don't skip errors that seem "minor"

**Critical:** Using incorrect terminology or violating style rules will fail CI/CD pipelines.

## SEO Guidelines

These guidelines ensure your content is discoverable by search engines, AI systems, and users.

### Page Structure and Headings

- **H1 uniqueness**: **ALWAYS** ensure H1 titles are unique across all documentation
- **Keyword inclusion**: **ALWAYS** include the primary keyword naturally in H1s
- **Descriptive titles**: **AVOID** vague titles like "Overview" or "Introduction"
  - **Good**: `# Configure data views in Kibana [configure-data-views]`
  - **Bad**: `# Data views [data-views]`
- **Heading specificity**: **AVOID** generic H2/H3 headings like "Settings" or "Configuration". Use descriptive headings that include relevant keywords where natural

### Introductory Paragraphs

The first paragraph after the H1 is **CRITICAL** for both users and search engines.

- **Page purpose**: **ALWAYS** summarize the page purpose in one to three clear sentences
- **User outcomes**: **ALWAYS** state what users will learn or accomplish
- **Keyword placement**: **ALWAYS** include primary and secondary keywords naturally in the first one to two sentences
- **Front-loading**: **ALWAYS** place the most important information first. The first 150-160 characters may be used for search snippets
- **Context**: Address user intent and provide essential context

See `@3-tasks/page-opening.instructions.md` for detailed guidance.

### Content Structure and Optimization

- **Keywords**: **ALWAYS** incorporate relevant keywords naturally throughout content. **NEVER** force keywords unnaturally
- **Unique content**: **ALWAYS** ensure unique, valuable content on every page. **AVOID** duplicate content across pages
- **Comprehensive coverage**: **ALWAYS** provide substantial information that fully answers user questions
- **Scannability**: **ALWAYS** break content into scannable sections with visual elements and short paragraphs

### Lists and Structured Content

- **List length**: **LIMIT** lists to five to seven items when possible. Group longer lists logically
- **Keywords in lists**: **INCORPORATE** relevant keywords naturally in list items where they fit contextually
- **Mobile accessibility**: **ENSURE** all table content is accessible on mobile devices

### Link Optimization

- **Internal link priority**: **PRIORITIZE** internal links over external ones for SEO value
- **Link relevance**: **AVOID** overlinking. **ONLY** include the most relevant and helpful connections
- **Regular audits**: Regularly audit external links for accuracy and continued relevance

### Multimedia and Visual Content

- **Image filenames**: **ALWAYS** use descriptive, lowercase filenames with hyphens
  - Good: `kibana-dashboard-setup.png`
  - Bad: `image1.png`, `Screenshot 2024.png`
- **Text in images**: **NEVER** embed critical text within images as it's not searchable
- **Unique visuals**: **ALWAYS** ensure images are unique and directly support the content
- **Text alternatives**: **ALWAYS** ensure all critical information is available in text format, not just in videos
- **Image compression**: Compress images and videos for optimal web performance and mobile loading speeds

### URL Structure

URLs are determined by the file and directory structure. For SEO optimization:

- **Title alignment**: **ALWAYS** ensure URLs align with page titles and H1 headings
- **URL clarity**: **ALWAYS** keep URLs short, descriptive, and keyword-focused

### Mobile-Friendly Content

Write content that works well on mobile devices:

- **Scannable formatting**: **ALWAYS** use short paragraphs, bullet points, and clear headings for mobile readability
- **Scrolling**: **AVOID** creating content that requires horizontal scrolling, such as very wide code blocks or tables
- **Clear instructions**: **ALWAYS** reference UI elements clearly without relying on precise positioning that may differ on mobile

### Content Accuracy and Versioning

When creating or updating content:

- **Versioning**: **ALWAYS** use appropriate `applies_to` tags when features are version-specific (see `@2-syntax/applies-to.instructions.md`)
- **Terminology**: **MAINTAIN** consistent terminology and technical accuracy throughout the content
- **Current information**: **ALWAYS** ask for version information or current status when uncertain about feature availability

### Version Information in Content

**These docs are for Elastic Stack version 9 and later.**

**DO NOT mention versions prior to 9:**
- ❌ "Access to {{product.kibana}} (version 8.0 or later)"
- ❌ "Requires {{product.elasticsearch}} 7.x or 8.x"
- ❌ "Available since version 8.11"

**Only specify version if feature is introduced AFTER 9.0:**
- ✅ "Access to {{product.kibana}} (version 9.1 or later)" - for features introduced in 9.1
- ✅ "Requires {{product.elasticsearch}} 9.2+" - for features introduced in 9.2
- ✅ "Access to {{product.kibana}}" - for features available since 9.0 (no version needed)

**Examples:**

**Good (feature available since 9.0):**
```markdown
## Requirements
- Access to {{product.kibana}}
- Admin privileges
```

**Good (feature introduced in 9.1):**
```markdown
## Requirements
- Access to {{product.kibana}} (version 9.1 or later)
- The `enableNewFeature` setting enabled
```

**Bad (mentions pre-v9):**
```markdown
## Requirements
- Access to {{product.kibana}} (version 8.11 or later)
```

### Ongoing Maintenance

- Regularly audit content for accuracy and broken links
- Set up redirects when removing or merging pages to preserve SEO value (update `redirects.yml`)
- Review user feedback to identify unclear sections that need improvement
- Update screenshots and UI references when interfaces change
- Refresh code examples to reflect current product versions

## Text Formatting

### Bold vs Monospace

**Use bold** for UI elements:
- Buttons, apps, tabs, menus: **Save**, **Discover**, **Advanced**
- Field labels in forms: the **Name** field
- UI elements users see and interact with

**Use monospace** for technical elements:
- Code, commands, file paths: `npm install`, `/etc/kibana/kibana.yml`
- User inputs/values: enter `my-index`
- Data field names, parameters: the `status_code` field
- Configuration settings: `server.port`

**Key distinction:**
- "In the **Name** field, enter `my-dashboard`" ✅
- "Filter by the `status` field" ✅

**See** `@2-syntax/markdown-syntax.instructions.md` for complete formatting guidelines.

## Writing Style Guidelines

### Avoid Specific Counts Before Lists

Use generic terms instead of specific numbers when introducing lists. This makes content more maintainable when items are added or removed.

**Good:** "Several approaches are available:", "Multiple options include:", "Various methods can be used:"

**Bad:** "Three approaches are available:", "Five options include:", "Two methods can be used:"

### Avoid Condescending Language

Don't use words that sound condescending, inaccessible, or excluding:
- Avoid "teaching" → use "showing" or "explaining"
- Avoid "enable/disable" in user-facing docs → use "turn on/turn off" or "activate/deactivate"
- Avoid "simply" or "just" → often unnecessary and can make users feel inadequate

### Don't Repeat Yourself

- Don't repeat the H1 title verbatim in the first sentence
- Don't repeat the frontmatter description in the opening paragraph
- Don't have two consecutive paragraphs that repeat each other in the introduction
- Each sentence should add new value

## Related Instructions

- **Markdown syntax**: See `@2-syntax/markdown-syntax.instructions.md` for formatting
- **Substitutions**: See `@2-syntax/substitutions.instructions.md` for product names
- **applies_to**: See `@2-syntax/applies-to.instructions.md` for version tagging
- **Page openings**: See `@3-tasks/page-opening.instructions.md` for first paragraph guidance
- **Frontmatter**: See `@2-syntax/frontmatter-structure.instructions.md` for metadata

