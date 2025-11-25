# Substitutions Instructions

Substitutions are predefined variables that automatically expand to their values when the documentation is built. You **MUST** use them to ensure consistency and maintainability.

## Why Use Substitutions

- **Consistency**: Product names, features, and UI elements are rendered identically across all documentation
- **Maintainability**: When terminology changes, update once in configuration rather than across hundreds of files
- **Required**: Linting will fail if you use direct names instead of substitutions

## Where Substitutions Are Defined

Local repository substitutions are defined in the `docset.yml` file. Always refer to this file for the complete, authoritative list of available substitutions.

## Syntax

Substitutions use two naming patterns:
- **Namespaced**: `{{namespace.name}}` (e.g., `{{product.kibana}}`)
- **Direct**: `{{name}}` (e.g., `{{esql}}`, `{{ecloud}}`)

**CRITICAL**: Always use the exact pattern as defined in configuration files. **DO NOT** invent new substitutes or modify existing patterns. If a namespaced version exists (e.g., `{{product.kibana}}`), use it. If only a direct version exists (e.g., `{{esql}}`), use that.

## Common Required Substitutes

### Products and Components (namespaced)

Use the `{{product.name}}` pattern for all Elastic products:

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

### Deployment Types (direct naming)

- `{{ece}}` instead of "Elastic Cloud Enterprise"
- `{{eck}}` instead of "Elastic Cloud on Kubernetes"
- `{{ech}}` instead of "Elastic Cloud Hosted"

### Features and UI (direct naming)

- `{{ecloud}}` instead of "Elastic Cloud"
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

## Usage Examples

### In Regular Text

```markdown
Configure {{product.kibana}} to connect to {{product.elasticsearch}}.

Deploy {{product.elasticsearch}} on {{ece}} or {{eck}}.

Create a {{data-source}} in {{product.kibana}} to access your data.

Use {{esql}} queries in the **Discover** app to analyze your logs.
```

### Acronyms on First Use

**ALWAYS spell out acronyms on first occurrence** with the substitute in parentheses, then use the substitute alone for subsequent references.

**First occurrence in a page:**
```markdown
Elasticsearch Query Language ({{esql}}) makes it easier to query your data.
```

**Subsequent occurrences:**
```markdown
Use {{esql}} to filter and aggregate results. {{esql}} queries run directly in the cluster.
```

**Other examples:**
```markdown
First: Elastic Cloud Enterprise ({{ece}}) provides...
Later: Deploy {{ece}} in your datacenter...

First: A {{data-source-cap}} (formerly known as an index pattern) defines...
Later: Create a {{data-source}} to access your indices...
```

**Exceptions:** Well-known acronyms like API, URL, HTTP, UI, JSON, YAML don't need to be spelled out on first use.

### In Code Blocks

Substitutions are processed **BEFORE** code blocks are rendered, but you **MUST** add `subs=true` to the code block directive for them to work:

````markdown
```bash subs=true
# Install {{product.elasticsearch}}
curl -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-8.12.0-linux-x86_64.tar.gz
```
````

**Important**: Always add `subs=true` when you want substitutions to work in code blocks.

## Frontmatter Exception

**DO NOT use substitutions in frontmatter fields**. Frontmatter is not processed for substitutions. Use plain text:

```yaml
---
description: Configure Kibana to connect to Elasticsearch clusters.
---
```

Not:
```yaml
---
description: Configure {{product.kibana}} to connect to {{product.elasticsearch}} clusters.
---
```

## Finding All Available Substitutes

To find the complete list of available substitutes:

1. Open `docset.yml` in the repository root
2. Look for the `substitutions:` section
3. Use exactly as defined (including namespace if present)

The substitutes documented in this file are the most commonly used patterns, but `docset.yml` is the single source of truth.

## Linting and Verification

After writing or editing content:

1. Run linting on your files
2. Look for "Use substitute..." errors
3. Fix ALL substitute errors before considering work complete

Using direct names instead of substitutes will fail CI/CD pipelines and cause build errors.

## Key Rules

- **ALWAYS** use substitutions for product names, deployment types, features, and UI elements
- **NEVER** invent new substitutes
- **NEVER** modify existing substitute patterns
- **DO NOT** use substitutes in frontmatter
- **ALWAYS** add `subs=true` to code blocks when using substitutions
- **ALWAYS** check `docset.yml` for the authoritative list

