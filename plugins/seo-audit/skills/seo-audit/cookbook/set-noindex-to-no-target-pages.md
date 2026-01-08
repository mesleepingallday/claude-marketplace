# Set Noindex to No-Target Pages

## Purpose

Eliminate duplicate content, thin content, and low-value pages from Google's index by systematically categorizing URLs into NOINDEX, INDEX, or VERIFY buckets.

## URL Categorization Framework

### URLs to NOINDEX

| Pattern | Example | Reason |
|---------|---------|--------|
| Pagination beyond page 1 | `/products?page=2` | Duplicate content |
| Sorting parameters | `/products?sort=price-asc` | Duplicate content |
| Price range filters | `/products?price=100-200` | Low value, duplicate |
| Brand filters | `/products?brand=nike` | Often thin content |
| Size/color filters | `/products?size=large` | Duplicate product lists |
| Search results | `/search?q=keyword` | Dynamic, thin content |
| Tag archives | `/tag/keyword` | Often duplicate of categories |
| Author archives | `/author/name` | Unless author-focused site |
| Date archives | `/2024/01/` | Redundant with main archives |
| Utility pages | `/cart`, `/checkout`, `/account` | No SEO value |

### URLs to INDEX

| Pattern | Example | Reason |
|---------|---------|--------|
| Product pages | `/product/item-name` | Core content |
| Base collection pages | `/collections/category` | Category landing pages |
| Blog posts | `/blog/article-title` | Content marketing |
| Landing pages | `/services/service-name` | Conversion pages |
| Informational pages | `/about`, `/contact` | Trust signals |

### URLs to VERIFY

| Pattern | Action |
|---------|--------|
| First pagination page | Usually index, verify canonical |
| Combined filters | Analyze traffic/value |
| Special landing pages | Check content uniqueness |

## Implementation Workflow

### Step 1: Export All URLs

Get complete URL list from sitemap or crawl.

### Step 2: Pattern Matching

Apply categorization rules (~80% accuracy expected).

### Step 3: Verify Uncertain Cases

Use pulse-fetch MCP to analyze:
- Page content uniqueness
- Traffic value
- Conversion potential

### Step 4: Generate Implementation Plan

Create actionable list by platform.

## Platform-Specific Implementation

### Shopify (Liquid)

```liquid
{% if current_page > 1 %}
  <meta name="robots" content="noindex, follow">
{% endif %}

{% if collection.current_filters.size > 0 %}
  <meta name="robots" content="noindex, follow">
{% endif %}
```

### WordPress (PHP)

```php
// In functions.php or theme
function add_noindex_to_filtered_pages() {
    if (is_paged() || is_search() || is_tag()) {
        echo '<meta name="robots" content="noindex, follow">';
    }
}
add_action('wp_head', 'add_noindex_to_filtered_pages');
```

### robots.txt

```
# Block parameter-based URLs
Disallow: /*?sort=
Disallow: /*?page=
Disallow: /*?price=
Disallow: /search
Disallow: /tag/
```

## Expected Results

Typical site analysis shows:
- 50-70% of filtered/paginated URLs warrant noindexing
- Major categories: pagination (20-30%), filters (15-25%)
- Core indexable content: 30-50% of total URLs

## Post-Implementation

1. Monitor GSC for coverage changes
2. Check for crawl budget improvements
3. Verify important pages remain indexed
4. Consider canonical tags as alternative for some filtered pages

## Alternative: Canonical Tags

For pages you want crawled but not indexed separately:

```html
<link rel="canonical" href="https://example.com/base-page">
```

Use for:
- Filtered pages that should consolidate to base collection
- Pagination pointing to page 1
- Parameter variations of same content
