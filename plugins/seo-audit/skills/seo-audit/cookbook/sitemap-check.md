# Sitemap Check

## Overview

Systematic approach to auditing website sitemaps, including XML sitemaps, HTML sitemaps, and robots.txt configurations.

## Sitemap Types

### XML Sitemaps

Machine-readable files for search engine crawling.

**Common Locations:**
- `/sitemap.xml`
- `/sitemap_index.xml`
- `/wp-sitemap.xml` (WordPress)

**Common Generators:**
- Yoast SEO
- Rank Math
- All in One SEO

### HTML Sitemaps

User-friendly navigation aids for visitors.

**Common Locations:**
- `/sitemap/`
- `/sitemap.html`
- `/site-map/`

## Workflow

### Step 1: Check XML Sitemaps

Fetch standard XML sitemap URLs:
```
{site_url}/sitemap.xml
{site_url}/sitemap_index.xml
```

### Step 2: Check HTML Sitemaps

Test common HTML sitemap locations:
```
{site_url}/sitemap/
{site_url}/sitemap.html
```

### Step 3: Validate robots.txt

Check robots.txt for sitemap references:
```
{site_url}/robots.txt
```

Ensure it contains: `Sitemap: {sitemap_url}`

### Step 4: Compile Report

Document findings with status codes and metadata.

## HTTP Status Interpretation

| Code | Meaning |
|------|---------|
| 200 | Success - sitemap exists |
| 404 | Not found - sitemap missing |
| 301/302 | Redirect - follow to final location |

## Output Format

| Sitemap Type | Status | URL | Last Modified |
|--------------|--------|-----|---------------|
| XML Sitemap | Found/Missing | URL | Date |
| XML Index | Found/Missing | URL | Date |
| HTML Sitemap | Found/Missing | URL | N/A |
| robots.txt Reference | Found/Missing | N/A | N/A |

## Remediation

### Missing XML Sitemap

Install SEO plugin (Yoast, Rank Math, etc.):
1. Go to WordPress admin
2. Plugins > Add New
3. Search for SEO plugin
4. Install and activate
5. Configure sitemap settings

### Missing HTML Sitemap

Create dedicated sitemap page:
1. Create new page titled "Sitemap"
2. Use sitemap plugin or manually list pages
3. Link from footer

### Missing robots.txt Reference

Add sitemap directive to robots.txt:
```
Sitemap: https://example.com/sitemap.xml
```
