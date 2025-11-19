# Add Meta Descriptions to Markdown Files

Task: Add description fields to the frontmatter of markdown files in the @dashboards/ folder following Google's meta description best practices (@https://developers.google.com/search/docs/appearance/snippet).

## Requirements

- **Length**: Maximum 200 characters
- **Context with features**: Include "with [feature/tool name]" to establish which feature, tool, query language, or method the page covers (e.g., "with Discover", "with ES|QL in Discover", "with Lens visualizations", "with saved searches")
- **Value-focused**: Emphasize benefits, outcomes, and what users will accomplish or understand
- **Action-oriented**: Use action verbs directly addressing users (e.g., "Explore", "Configure", "Analyze", "Create", "Query", "Detect")
- **Factual and impersonal**: Avoid phrases like "you can" or "users can"
- **Specific**: Summarize the page's concrete value - what problems it helps solve, what capabilities it enables, what insights users gain
- **Unique**: Each description should reflect the specific content and purpose of its page
- **Complete sentences**: Descriptions MUST read as full, informative sentences, not fragments or labels
- **Content type indicators**: For specific page types, work the content type naturally INTO the sentence structure:
  - **Tutorials**: Use phrases like "Step-by-step tutorial for building..." or "End-to-end tutorial for learning how to..." at the START of the sentence
  - **Reference pages**: Incorporate list or reference naturally in the sentence (e.g., "Complete reference of...", "List of...", not "Reference - Compare...")
  - **Troubleshooting pages**: Use "Troubleshooting guide for..." at the START of the sentence
  - **Do NOT** use content type labels with dashes like "Reference -", "Tutorial -", or "Guide -"
  - **Do NOT** use generic labels like "Overview", "Guide", or "How-to" for standard procedural pages

## Rules

- Also edit files that already have a description field in the frontmatter, unless all files in the same folder already have a description
- Add the description field within the existing frontmatter YAML block
- Maintain existing frontmatter structure and formatting
- **Do NOT use Jinja2 substitution variables** (like `{{kib}}`, `{{es}}`, `{{esql}}`, `{{data-source}}`) in descriptions - they are not parsed in frontmatter. Use plain text (e.g., "Kibana", "Elasticsearch", "ES|QL", "data views")
- Don't use the words "teaching", "enable", "disable" or any terms that sound condescending, inaccessible, or excluding
- Don't mention version numbers
- Don't include special characters after `description:` that create parsing issues, especially `:`

## Pattern Examples

### For tutorials:
```yaml
description: Step-by-step tutorial for building a time series dashboard with ecommerce data, including custom intervals, percentiles, and multi-layer visualizations.
```

```yaml
description: Step-by-step tutorial for building log monitoring dashboards with web server data, covering metrics, traffic analysis, and common Lens visualization patterns.
```

```yaml
description: Collection of step-by-step tutorials for building dashboards with sample data, covering visualization techniques and analytical workflows applicable to any dataset.
```

### For reference pages (work "reference" naturally into the sentence):
```yaml
description: Compare visualization capabilities across Lens, TSVB, aggregation-based editors, Vega, and Timelion. Reference tables list supported chart types, features, and aggregations.
```

```yaml
description: Complete reference of Canvas expression language functions for data transforms, type casting, and sub-expressions. Build powerful workpad visualizations with function documentation.
```

### For troubleshooting pages:
```yaml
description: Troubleshooting guide for Graph API issues including missing results, slow performance, and noisy connections. Understand sampling strategies and limitations.
```

### For standard how-to/procedural pages:
```yaml
description: Add interactive filter controls to dashboards with Options lists, Range sliders, and Time sliders. Enable viewers to dynamically filter data and focus on specific segments.
```

```yaml
description: Create dashboards with visualizations, controls, and content from the library. Configure settings, organize panels, and save custom analytics views for data exploration.
```

### Pattern detection example (186 chars):
```yaml
description: Detect patterns in unstructured logs with Discover's pattern analysis. Categorize log messages, identify common structures, and filter out noise during troubleshooting.
```

## Key Rule: NO label prefixes

**WRONG:**
```yaml
description: Reference - Compare visualization capabilities...
description: Tutorial - Build time series dashboards...
description: Guide - Manage dashboards by searching...
```

**CORRECT:**
```yaml
description: Compare visualization capabilities... Reference tables list...
description: Step-by-step tutorial for building time series dashboards...
description: Manage dashboards by searching...
```