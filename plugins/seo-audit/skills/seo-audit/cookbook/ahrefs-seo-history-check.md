# Ahrefs SEO History Check

## Purpose

This workflow fetches SEO metrics from Ahrefs and updates a Google Sheet with Domain Rating, URL Rating, Backlinks, Referring Domains, Total Keywords, and Organic Traffic for historical tracking.

## Prerequisites

- Ahrefs MCP server configured with API access
- Google Sheets MCP server configured with read/write permissions
- Target sheet with proper structure

## Variables Required

- `CLIENT_SITE_URL` - The domain to analyze
- `GOOGLE_SHEETS_SPREADSHEET_ID` - Target spreadsheet ID
- `SEO_HISTORY_CHECK_SHEET_ID` - Specific sheet for SEO history

## Workflow

### Step 1: Fetch Ahrefs Metrics

Use the batch-analysis endpoint to retrieve all metrics in a single API call:
- domain_rating
- url_rating
- backlinks
- refdomains
- org_keywords
- paid_keywords
- org_traffic

### Step 2: Read Sheet Structure

Read the Google Sheet to identify:
- Metric row locations
- Overview column position

### Step 3: Process Response

Process the Ahrefs response:
- Calculate Total Keywords = organic_keywords + paid_keywords

### Step 4: Update Sheet

Execute batch updates to populate cells with retrieved metrics.

## Metric Guidance

| Metric | Scale | Interpretation |
|--------|-------|----------------|
| Domain Rating (DR) | 0-100 | Backlink profile strength compared to competitors |
| URL Rating (UR) | 0-100 | Specific page's backlink profile strength |

**Priority Areas:**
- Address DR under 30
- Address Referring Domains below 50

## Implementation Tips

- Run monthly or quarterly to track SEO progress
- Allow 4-8 weeks for metric changes to reflect after link-building efforts
- Batch-analysis endpoint is efficient (returns all metrics in single call)

## Troubleshooting

| Issue | Possible Cause |
|-------|---------------|
| Low ratings | Insufficient backlinks |
| High backlinks, flat traffic | Quality concerns with backlinks |
| Keywords acquired but poor rankings | Competition or content quality issues |
