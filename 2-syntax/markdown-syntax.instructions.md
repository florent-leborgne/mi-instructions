# Markdown Syntax for Elastic Documentation

This guide covers the Markdown syntax and special components used in Elastic documentation built with the `docs-builder` system.

## Comments

Comments in Markdown files use the `%` symbol and are **CRITICAL** for documentation maintenance. You **MUST** read and understand all comments when updating documentation.

### Comment Syntax

- **Single-line comments**: `% This is a comment`
- **Inline comments**: `Some text % This explains the text`
- **Block comments**: Use `%` at the beginning of each line

### When to Use Comments

- **Explaining complex logic**: Clarify why content is structured a certain way
- **Version-specific notes**: Document when content was added, changed, or removed
- **Cross-reference information**: Note relationships between different sections or files
- **Temporary notes**: Mark content that needs attention in future updates

**ALWAYS** sign your comments with your LLM agent name and date.

Example:
```markdown
% Updated for 9.1 release - added new ML features section
% Agent: Claude, 2024-11-25
```

## Headings

- Always use sentence case for headings
- Add anchor names to headings using the `[anchor-name]` syntax

**Examples:**
```markdown
# Configure data views in Kibana [configure-data-views]
## Set up index patterns [index-patterns]  
### Advanced configuration options [advanced-config]
```

**Note:** Do NOT use `{#anchor-name}` syntax - always use square brackets `[anchor-name]`.

## Emphasis

### Bold (`**text**`)

Use bold **ONLY** for user interface elements that are explicitly rendered in the UI:

**Use bold for:**
- Buttons: the **Save** button, click **Apply**
- App names: the **Discover** app, open **Dashboards**
- Tabs: the **General** tab, select the **Advanced** tab
- Menu items: select **Stack Management**, choose **Index Patterns**
- Dialog titles: the **Create data view** dialog
- Field labels in forms: enter a value in the **Name** field
- Page titles in the UI: navigate to the **Users** page
- Sections/panels: in the **Visualization** panel

**Examples:**
```markdown
1. Open the **Discover** app.
2. Click the **Add field** button.
3. In the **Name** field, enter `status_code`.
4. Select the **Advanced** tab.
```

### Italic (`*text*`)

Use italic **ONLY** for introducing new terms for the first time:

```markdown
A Metricbeat *module* defines the basic logic for collecting data from a specific service.
```

After the first introduction, use the term without italics:
```markdown
Each module can have multiple metricsets. Configure modules in the modules.d directory.
```

### Monospace (`` `text` ``)

Use monospace **ONLY** for technical elements that users type, read from code, or reference in technical contexts:

**Use monospace for:**
- Code: `const result = await fetch()`
- Commands: run `npm install`
- File paths: edit `/etc/kibana/kibana.yml`
- File names: open `config.json`
- Directory names: navigate to `src/components`
- Field names in data/API: the `status_code` field
- Parameter names: set the `timeout` parameter
- Values users input: enter `8.0.0`
- Configuration settings: set `elasticsearch.hosts`
- API endpoints: `GET /api/saved_objects`
- Environment variables: `$PATH`, `NODE_ENV`
- JSON/YAML keys: the `name` property

**Examples:**
```markdown
1. Edit the `kibana.yml` file.
2. Set `server.port` to `5601`.
3. Run `bin/kibana` to start the server.
4. The API returns data in the `hits.hits` array.
5. Filter documents where `status_code` equals `404`.
```

### Key Distinction: UI vs Technical Context

**Same term, different formatting based on context:**

✅ **Correct:**
- "In the **Name** field, enter `my-dashboard`" (UI field label is bold, user input is monospace)
- "The **Status** column shows whether..." (UI column header is bold)
- "Filter by the `status` field" (data field name is monospace)
- "Open the **Visualize** app and create a `line` chart" (UI app is bold, chart type value is monospace)

❌ **Incorrect:**
- "In the `Name` field..." (UI field label should be bold)
- "Filter by the **status** field" (data field should be monospace)
- "Open the `Visualize` app" (app name should be bold)

## Lists

- **Numbered lists** (`1.`): Use for sequential steps
- **Bulleted lists** (`*` or `-`): Use for non-sequential items
- **ALWAYS** introduce a list with a complete sentence or a fragment ending in a colon

**Good:**
```markdown
Configure the following settings:

- API key authentication
- SSL certificates
- Timeout values
```

**Bad:**
```markdown
Configure the following settings
- API key authentication
```

## Tables

- Use to present structured data for easy comparison
- **ALWAYS** introduce a table with a sentence describing its purpose
- Keep tables simple; avoid merged cells

**Example:**
```markdown
The following table describes the available configuration options:

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `timeout` | integer | 30 | Connection timeout in seconds |
```

## Code Blocks

- Provide complete, runnable code samples where possible
- Use consistent indentation (2 spaces for JSON)
- **ALWAYS** apply syntax highlighting by specifying the language

````markdown
```json
{
  "key": "value"
}
```
````

### Code Blocks with Substitutions

To use substitutions in code blocks, add `subs=true`:

````markdown
```bash subs=true
# Install {{product.elasticsearch}}
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.12.0-linux-x86_64.tar.gz
```
````

See `@2-syntax/substitutions.instructions.md` for details.

## Dropdowns (Progressive Disclosure)

Use dropdowns to hide detailed information that users might not need immediately, reducing cognitive load.

### When to Use Dropdowns

- **Detailed explanations**: Complex concepts that would interrupt the main flow
- **Optional information**: Additional context that's helpful but not essential
- **Code examples**: Multiple implementation approaches or detailed code samples
- **Troubleshooting**: Common issues and solutions

### Dropdown Syntax

````markdown
:::{dropdown} Click to expand
:open:

This content is hidden by default but can be expanded by the user.

```json
{
  "example": "configuration"
}
```
:::
````

### Dropdown Best Practices

- **Use descriptive titles**: Make it clear what's inside
- **Keep content focused**: Don't put unrelated information in the same dropdown
- **Consider default state**: Use `:open:` for content that most users will need
- **DO NOT NEST**: Avoid putting dropdowns inside other dropdowns

## Tabs (Variants of Similar Instructions)

Use tabs when you have multiple approaches to the same task or different versions of similar content.

### When to Use Tabs

- **Operating systems**: Different installation procedures for Windows, macOS, and Linux
- **Deployment types**: Different instructions for {{ess}}, {{self}}, {{ece}}
- **Code languages**: Python, JavaScript, and Java examples
- **UI variations**: Different ways to accomplish the same task

### Tab Syntax

```markdown
:::::{tab-set}
::::{tab-item} Windows
:sync: windows

Install on Windows:

1. Download the Windows installer
2. Run the installer as administrator
::::

::::{tab-item} macOS
:sync: macos

Install on macOS:

1. Download the macOS installer
2. Double-click the `.pkg` file
::::

::::{tab-item} Linux
:sync: linux

Install on Linux:

1. Download the Linux tarball
2. Extract and run the installation script
::::
:::::
```

### Tab Best Practices

- **Use descriptive labels**: Make tab names clear and specific
- **Keep content parallel**: Ensure all tabs have similar structure and depth
- **Limit tab count**: Use 3-5 tabs maximum to avoid overwhelming users
- **Consider sync**: Use `:sync:` attributes when tabs should maintain state across page navigation

## Admonitions

Use these to draw attention to important information.

- `:::{warning}`: **CRITICAL**. Risk of data loss or a security vulnerability
- `:::{important}`: High importance. Risk of performance impact or system instability. Data is safe
- `:::{note}`: Relevant information. No serious repercussions if ignored
- `:::{tip}`: Helpful advice or a best practice

**Syntax:**
```markdown
:::{note}
This is a note with important context for the reader.
:::
```

## Links

Links are essential for navigation and cross-referencing. You **MUST** use them correctly to maintain documentation integrity and usability.

### Internal Links

#### Link to Other Documentation Pages

- **Use absolute paths**: Link using absolute paths from the documentation root for better maintainability
- **Be descriptive**: Link text should clearly indicate the destination
- **Verify accuracy**: Ensure links point to the correct pages and sections

```markdown
For more information, see [Installation guide](/docs/install/README.md).

Refer to [Security settings](/docs/security/configuration.md#authentication) for details.
```

#### Link to Specific Sections

- **Use anchor links**: Link to specific headings within pages
- **Verify anchors exist**: Ensure the target heading has the correct anchor

```markdown
See [Configuration options](#configuration-options) in this guide.

For troubleshooting, refer to [Common issues](/docs/troubleshooting.md#common-issues).
```

### External Links

#### When to Use External Links

- **Official documentation**: Links to product documentation, RFCs, or standards
- **Authoritative sources**: Links to reputable technical resources
- **Related tools**: Links to complementary software or services

#### External Link Guidelines

- **Open in new tab**: Use `{:target="_blank"}` for external links
- **Verify accessibility**: Ensure external sites are accessible
- **Regular maintenance**: Periodically check that external links still work

```markdown
For more information, see the [Elasticsearch documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html){:target="_blank"}.

Refer to the [RFC 7231 specification](https://tools.ietf.org/html/rfc7231){:target="_blank"} for HTTP details.
```

### Link Best Practices

- **Use absolute paths**: Prefer absolute paths over relative paths for better maintainability
- **Meaningful text**: Avoid generic phrases like "click here" or "read more"
- **Contextual placement**: Place links where they're most relevant
- **Consistent formatting**: Use consistent link styling throughout
- **Regular validation**: Check for broken links during content reviews

See `@2-syntax/style-guide.instructions.md` for accessibility requirements on link text.

## Content Patterns for Complex Scenarios

When content diverges significantly, use these patterns:

- **Tabs**: **USE** for mutually exclusive content, like procedures for different operating systems or code blocks for Serverless vs. Stack. Keep tab content minimal and focused
- **Admonitions (`note`, `tip`)**: **USE** for minor differences or to add small clarifications
- **Sibling Pages**: **USE AS A LAST RESORT**. If workflows are extremely different and complex, creating separate pages may be necessary

## Related Instructions

- **Substitutions**: See `@2-syntax/substitutions.instructions.md` for product names and features
- **applies_to**: See `@2-syntax/applies-to.instructions.md` for version/product tagging
- **Style guide**: See `@2-syntax/style-guide.instructions.md` for writing style rules
- **Documentation structure**: See `@3-tasks/documentation-structure.instructions.md` for content organization

