# Screaming Frog CLI Integration

## Installation

### Windows

```powershell
# Download and install Screaming Frog SEO Spider
# Add to PATH or create alias
$env:PATH += ";C:\Program Files\Screaming Frog SEO Spider"
```

### macOS

```bash
# Install via download from website
# Create symlink
ln -s "/Applications/Screaming Frog SEO Spider.app/Contents/MacOS/ScreamingFrogSEOSpider" /usr/local/bin/screaming-frog
```

### Linux

```bash
# Download and extract
wget https://download.screamingfrog.co.uk/products/seo-spider/ScreamingFrogSEOSpider-XX.X.deb
sudo dpkg -i ScreamingFrogSEOSpider-XX.X.deb
```

## Configuration Files

### Basic Config (basic-crawl.config)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
  <crawl>
    <max-depth>3</max-depth>
    <max-urls>10000</max-urls>
    <respect-robots>true</respect-robots>
  </crawl>
  <spider>
    <user-agent>SEO-Audit-Bot/1.0</user-agent>
    <crawl-speed>fast</crawl-speed>
  </spider>
</config>
```

### Deep Crawl Config (deep-crawl.config)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<config>
  <crawl>
    <max-depth>10</max-depth>
    <max-urls>100000</max-urls>
    <follow-external>false</follow-external>
  </crawl>
  <extraction>
    <page-titles>true</page-titles>
    <meta-descriptions>true</meta-descriptions>
    <headings>true</headings>
    <images>true</images>
    <links>true</links>
  </extraction>
</config>
```

## Integration Script

```bash
#!/bin/bash
# complete-seo-audit.sh

CLIENT_SITE_URL=$1
OUTPUT_DIR=$2
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
AUDIT_DIR="${OUTPUT_DIR}/${TIMESTAMP}"

# Create output directory
mkdir -p "${AUDIT_DIR}"

# Run crawl
echo "Starting crawl of ${CLIENT_SITE_URL}..."
screaming-frog-cli crawl "${CLIENT_SITE_URL}" "${AUDIT_DIR}" --config ./configs/deep-crawl.config

# Export reports
echo "Exporting reports..."
screaming-frog-cli export "${AUDIT_DIR}" csv "${AUDIT_DIR}/reports/all-pages.csv"
screaming-frog-cli export "${AUDIT_DIR}" csv "${AUDIT_DIR}/reports/errors.csv" --filter "status:4xx,5xx"

# Generate summary
echo "Audit complete. Reports saved to ${AUDIT_DIR}"
ls -lh "${AUDIT_DIR}/reports/"
```

## Crawl Size Guidelines

| Site Size | Pages | Recommended Settings |
|-----------|-------|---------------------|
| Small | <1,000 | No limits needed |
| Medium | 1,000-10,000 | max-depth 5-7 |
| Large | >10,000 | URL sampling or segment crawls |

## Crawl Speed Settings

| Environment | Setting | Use Case |
|-------------|---------|----------|
| Fast network | fast | Production servers |
| Slow/shared hosting | slow | Avoid server overload |
| Development | medium | General testing |

## Authentication

```bash
# Basic authentication
screaming-frog-cli crawl https://example.com ./output/ --auth-user username --auth-pass password

# Cookie-based authentication
screaming-frog-cli crawl https://example.com ./output/ --cookies "session=abc123"
```

## JavaScript Rendering

```bash
# Enable JS rendering for SPAs
screaming-frog-cli crawl https://example.com ./output/ --render-js

# With specific browser
screaming-frog-cli crawl https://example.com ./output/ --render-js --browser chrome
```

## Common Issues

| Issue | Solution |
|-------|----------|
| Crawl too slow | Increase threads, reduce extraction |
| Out of memory | Reduce max URLs, use database mode |
| Missing pages | Check robots.txt, increase depth |
| Auth required | Use --auth-user/--auth-pass flags |
| JS content missing | Enable --render-js flag |

## Best Practices

1. Always respect robots.txt in production
2. Run during off-peak hours for large sites
3. Start with limited depth for initial assessment
4. Save crawl data for historical comparison
5. Use database mode for sites >50,000 URLs
