---
name: audit
description: Run a comprehensive SEO audit on a website
arguments:
  - name: url
    description: The URL to audit
    required: true
---

Run a comprehensive SEO audit on the provided URL using the seo-audit skill.

## Target URL

$ARGUMENTS.url

## Audit Workflow

Follow the workflow defined in the seo-audit skill to conduct a complete SEO audit covering:

### 1. SEO History Check
- Domain Rating (DR)
- URL Rating (UR)
- Backlinks and Referring Domains
- Organic Keywords and Traffic

### 2. Security & Site Info
- SSL Certificate status
- CMS detection and version
- Site basics (favicon, site name, language)

### 3. Business Trust Pages
- Privacy Policy
- Terms & Conditions
- About, Contact, Team pages
- Testimonials and FAQs

### 4. Site Crawling
- XML Sitemap presence and validity
- HTML Sitemap
- Noindex directives
- Indexation status in GSC

### 5. Page Structure & Metadata
- Meta titles and descriptions
- Open Graph tags and featured images
- Schema markup
- Heading hierarchy

### 6. Link Structure
- Internal linking analysis
- Broken links (4xx, 5xx)
- Redirect chains

### 7. User Experience
- Core Web Vitals
- Page speed
- Mobile responsiveness

### 8. Image Optimization
- Alt text coverage
- Image file sizes
- Next-gen formats

### 9. Online Reputation
- Google Business Profile
- Social media presence

## Output

Generate a comprehensive audit report with:
- Executive summary
- Prioritized findings (Critical, High, Medium, Low)
- Actionable recommendations
- Export to Google Sheets if configured
