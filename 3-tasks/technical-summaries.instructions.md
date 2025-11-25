# Technical Summaries for How-To Guides

**Status**: Not yet implemented. These guidelines are reserved for future use.

## Purpose

Technical summaries help experienced users quickly understand complex workflows without reading the entire guide. They provide a condensed overview of key configuration settings, commands, or UI paths.

## When to Include Technical Summaries

Add technical summaries to how-to guides when the task involves:

- **Configuration tasks**: Guides that require editing configuration files (kibana.yml, elasticsearch.yml)
- **Scripting or coding**: Tasks involving Painless scripts, API calls, or custom code
- **Multi-step workflows**: Complex procedures with 5+ steps across different UIs or systems
- **Advanced features**: Features requiring special setup or technical knowledge
- **Troubleshooting**: Diagnostic procedures with multiple investigation paths

## What to Include in Technical Summaries

- Key configuration settings with exact names (e.g., `data.search.sessions.enabled: true`)
- Essential commands or API calls
- The main UI path or workflow (e.g., "From Discover, select Alerts > Create rule")
- Where settings are stored or how they work (e.g., "stored in data view definition, computed at query time")

## Format and Placement

**Label**: Use "**Technical summary**:" (not "Quick summary for advanced users")

**Placement**: After the problem statement/brief solution overview, before prerequisites (lines 5-7 in the opening)

## Examples

### For Configuration Tasks

```markdown
# Enable background search sessions in Kibana

Background search sessions allow long-running queries to complete even after users navigate 
away from Discover or Dashboards. This guide shows you how to enable and configure this feature.

**Technical summary**: Enable by setting `data.search.sessions.enabled: true` in `kibana.yml`. 
From **Discover** or **Dashboards**, click **Send to background** to run long queries asynchronously. 
Monitor status and restore results using the background searches toolbar button.

**Prerequisites:**
- Admin access to kibana.yml configuration
- Kibana 7.14 or later
```

### For Scripting Tasks

```markdown
# Add runtime fields to data views in Discover

Runtime fields compute values at query time using Painless scripts. This guide walks you through 
creating runtime fields to transform and analyze data without reindexing.

**Technical summary**: In **Discover**, click **Add a field** from the fields sidebar, select the 
field type, write a Painless script using `emit(value)` to compute the field value from source data, 
and save to the data view. Runtime fields are stored in the data view definition and computed at 
query time.

**Prerequisites:**
- Edit permissions for data views
- Basic understanding of Painless scripting
```

### For Multi-Step Workflows

```markdown
# Create search threshold alert rules from Discover

Search threshold rules trigger alerts when query results meet specified conditions. This guide 
shows you how to configure rules that monitor your data and notify you of important events.

**Technical summary**: From **Discover** with your query configured, select **Alerts > Create search 
threshold rule**, configure threshold conditions and time window, select a connector (email, Slack, 
PagerDuty, webhook), and save the rule. Manage rules in **Stack Management > Rules**.

**Prerequisites:**
- Alerting permissions in Kibana
- At least one connector configured
```

### For Troubleshooting

```markdown
# Troubleshoot high CPU usage in Elasticsearch nodes

High CPU usage can indicate indexing bottlenecks, complex queries, or garbage collection issues.
This guide helps you diagnose the root cause and apply appropriate solutions.

**Technical summary**: Check `GET _nodes/stats` for hot threads, review slow logs at 
`GET _settings/index.search.slowlog`, and examine GC patterns in monitoring. Common 
fixes: adjust `indices.query.bool.max_clause_count`, optimize mappings, or increase 
heap size.

**Prerequisites:**
- Access to Elasticsearch cluster monitoring
- Admin permissions to review node statistics and logs
```

## Guidelines

1. **Keep it concise**: 2-4 sentences maximum
2. **Be specific**: Include exact setting names, commands, or UI paths
3. **Focus on the workflow**: Provide the "what" and "where," not detailed "how"
4. **Use consistent formatting**: Bold UI elements, inline code for settings/commands
5. **Don't repeat prerequisites**: Technical summary describes the workflow, prerequisites list requirements

## Quality Checklist

- [ ] Technical summary is 2-4 sentences
- [ ] Includes specific configuration settings, commands, or UI paths
- [ ] Helps experienced users quickly assess relevance
- [ ] Doesn't duplicate the problem statement or prerequisites
- [ ] Uses consistent formatting (bold for UI, inline code for technical terms)

