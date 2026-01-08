# Pages aren't Indexed (GSC)

## Purpose

Extract all non-indexed pages from Google Search Console for a website and export them to a Google Sheet for analysis and action tracking.

## Non-Indexed Status Categories

- Discovered - currently not indexed
- Crawled - currently not indexed
- URL is unknown to Google
- Excluded by 'noindex' tag
- Blocked by robots.txt
- Duplicate without user-selected canonical
- Duplicate, Google chose different canonical

## Prerequisites

- GSC MCP server configured with API access
- Google Sheets MCP server configured
- Website verified in Google Search Console

## Workflow

### Step 1: Verify GSC Access

```
mcp__gsc__list_properties()
```

Confirm the target property is accessible.

### Step 2: Retrieve Sitemaps

```
mcp__gsc__list_sitemaps_enhanced()
```

Get list of submitted sitemaps for the property.

### Step 3: Extract URLs from Sitemaps

Use WebFetch to parse sitemap XML files and extract all URLs.

### Step 4: Batch URL Inspection

Process URLs in batches (maximum 10 URLs per API call):

```
mcp__gsc__url_inspection_batch(urls=[...])
```

### Step 5: Categorize Results

Group URLs by indexing status:
- Indexed
- Not indexed (with reason)

### Step 6: Export to Google Sheets

Use batch_update to populate spreadsheet with results.

## Output Structure

| Row | URL | Indexing Status | Reason | Action |
|-----|-----|-----------------|--------|--------|
| 1 | https://example.com/page1 | Indexed | - | - |
| 2 | https://example.com/page2 | Not Indexed | Crawled but not indexed | Review content |
| 3 | https://example.com/page3 | Not Indexed | Blocked by noindex | Verify intentional |

## Key Considerations

- Process URLs in batches to avoid API limits
- Verify GSC property format (domain: or sc-domain:)
- Prioritize high-value pages for resolution
- Large sites may have significant non-indexed portions

## Common Reasons for Non-Indexing

| Reason | Action |
|--------|--------|
| Crawled but not indexed | Improve content quality/uniqueness |
| Discovered but not crawled | Check internal linking |
| Blocked by robots.txt | Update robots.txt if needed |
| Excluded by noindex | Remove noindex if page should be indexed |
| Duplicate content | Set proper canonical tags |

## Follow-up Actions

1. Review high-priority unindexed pages
2. Request indexing for important pages
3. Fix technical issues blocking crawling
4. Improve content for thin pages
5. Monitor changes in GSC over time
