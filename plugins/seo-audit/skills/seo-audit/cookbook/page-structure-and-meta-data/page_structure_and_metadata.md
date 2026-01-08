# Page Structure & Metadata Audit

## Purpose

Comprehensive audit of page structure and metadata elements including meta tags, headings, schema markup, and featured images.

## Audit Areas

### 1. Meta Tags

| Element | Check | Optimal |
|---------|-------|---------|
| Meta Title | Present, unique, keyword-rich | 50-60 characters |
| Meta Description | Present, compelling, with CTA | 150-160 characters |
| Canonical URL | Present, self-referencing or correct | Absolute URL |
| Robots Meta | Appropriate index/follow directives | Based on page type |

### 2. Open Graph Tags

| Tag | Purpose |
|-----|---------|
| og:title | Social sharing title |
| og:description | Social sharing description |
| og:image | Featured image for social (1200x630px recommended) |
| og:url | Canonical URL for social |
| og:type | Content type (article, website, etc.) |

### 3. Heading Structure

| Check | Requirement |
|-------|-------------|
| H1 Tag | Single, unique, contains primary keyword |
| Heading Hierarchy | Logical order (H1 > H2 > H3) |
| Keyword Placement | Primary keyword in H1, variations in H2s |
| Content Alignment | Headings reflect content sections |

### 4. Schema Markup

| Schema Type | When to Use |
|-------------|-------------|
| Organization | Homepage, about page |
| LocalBusiness | Local businesses |
| Article | Blog posts, news |
| Product | E-commerce products |
| FAQ | FAQ sections |
| BreadcrumbList | Site navigation |

### 5. Featured Images

| Check | Requirement |
|-------|-------------|
| Presence | og:image tag present |
| Dimensions | 1200x630px minimum |
| File Size | Under 1MB |
| Alt Text | Descriptive, keyword-relevant |

## Workflow

### Step 1: Fetch Page

Use pulse-fetch or Playwright MCP to retrieve page HTML.

### Step 2: Extract Meta Tags

Parse HTML for:
- `<title>` tag
- `<meta name="description">`
- `<meta name="robots">`
- `<link rel="canonical">`
- Open Graph tags

### Step 3: Analyze Headings

Extract all headings and validate:
- Single H1 presence
- Logical hierarchy
- Keyword usage

### Step 4: Check Schema

Look for:
- JSON-LD script tags
- Microdata attributes
- Validate with schema.org

### Step 5: Validate Featured Image

Check og:image:
- URL accessibility
- Image dimensions
- File size

### Step 6: Generate Report

Compile findings in structured format.

## Output Format

| Element | Status | Current Value | Recommendation |
|---------|--------|---------------|----------------|
| Meta Title | Pass/Fail | [Current] | [Suggestion] |
| Meta Description | Pass/Fail | [Current] | [Suggestion] |
| H1 Tag | Pass/Fail | [Current] | [Suggestion] |
| og:image | Pass/Fail | [URL] | [Suggestion] |
| Schema | Pass/Fail | [Types found] | [Suggestion] |

## Integration with Google Sheets

Export audit results to designated worksheet:

```
mcp__google-sheets__update_cells(
  spreadsheet_id="...",
  sheet="Page Structure",
  range="A1:E100",
  data=[...]
)
```

## Common Issues

| Issue | Impact | Fix |
|-------|--------|-----|
| Missing meta description | Lower CTR in SERPs | Add compelling description |
| Multiple H1 tags | Confuses hierarchy | Keep single H1 |
| Missing og:image | Poor social sharing | Add featured image |
| No schema markup | Missing rich snippets | Implement relevant schema |
| Title too long | Truncated in SERPs | Shorten to 60 chars |
