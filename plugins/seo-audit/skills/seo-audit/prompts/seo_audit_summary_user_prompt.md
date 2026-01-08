# SEO Audit Summary Prompt

## Purpose

Generate comprehensive SEO audit summaries for client deliverables.

## Audit Phases

### Phase 1: Initial Setup

- Confirm website URL
- Configure crawl parameters
- Set up Screaming Frog settings
- Verify MCP tool access

### Phase 2: Crawl Execution

- Run Screaming Frog CLI tool
- Monitor crawl progress
- Export data in relevant formats
- Verify data completeness

### Phase 3: Analysis Areas

#### Technical SEO

- Broken links (404s, 500s)
- Redirect chains and loops
- Canonical tag implementation
- Mobile-friendliness
- Page speed metrics
- SSL/HTTPS status
- XML sitemap validation
- Robots.txt review

#### On-Page SEO

- Title tags (length, uniqueness, keywords)
- Meta descriptions
- Heading structure (H1-H6)
- Internal linking patterns
- Image optimization
- Content quality signals

#### Indexability

- Noindex/nofollow directives
- Orphaned pages
- URL structure
- Duplicate content
- Crawl depth issues

### Phase 4: Prioritization

Categorize findings by severity:

| Priority | Definition | Example |
|----------|------------|---------|
| Critical | Indexing blockers | Noindex on key pages |
| High | Significant SEO impact | Missing meta descriptions |
| Medium | Optimization opportunities | Title tag improvements |
| Low | Minor improvements | Image alt text |

### Phase 5: Report Generation

- Executive summary for stakeholders
- Category-specific details
- Actionable recommendations
- Google Sheets/Drive exports
- Visual evidence (screenshots)

### Phase 6: Deliverables

- Comprehensive audit report
- Spreadsheet with all findings
- Screenshots of critical issues
- Prioritized action plan
- Client-shareable links

## Summary Template

```markdown
# SEO Audit Summary: [Client Name]

## Executive Summary
[High-level findings and key recommendations]

## Critical Issues ([count])
[List critical issues requiring immediate attention]

## High Priority ([count])
[List high-priority optimizations]

## Medium Priority ([count])
[List medium-priority improvements]

## Low Priority ([count])
[List minor enhancements]

## Next Steps
1. [Immediate action]
2. [Short-term action]
3. [Long-term action]

## Resources
- Full Report: [link]
- Data Spreadsheet: [link]
- Supporting Screenshots: [link]
```

## Best Practices

- Make technical insights accessible to non-technical stakeholders
- Provide context for why each issue matters
- Include specific examples from the site
- Prioritize actionable recommendations
- Include estimated impact where possible
