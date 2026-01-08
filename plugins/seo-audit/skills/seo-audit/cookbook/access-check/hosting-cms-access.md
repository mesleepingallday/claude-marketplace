# Client Hosting & CMS Access Lookup

## Purpose

Retrieve hosting and CMS access information for clients using Zoho Projects and Google Sheets integration.

## Variables Required

- Client name and domain
- Zoho Project ID (optional - can be auto-resolved)
- Google Sheets spreadsheet and worksheet identifiers

## Prerequisites

- zoho-projects MCP configured and enabled
- google-sheets MCP configured and enabled

## Workflow

### Step 1: Portal Search

Locate the client project using both company name and domain terms:

```
mcp__zoho-projects__search_portal(search_term="client-name")
mcp__zoho-projects__search_portal(search_term="client-domain.com")
```

### Step 2: Project Searches

Query the project for credential-related keywords:

```
mcp__zoho-projects__search_portal(
  operation="search_project",
  project_id="...",
  search_term="login"
)

mcp__zoho-projects__search_portal(
  operation="search_project",
  project_id="...",
  search_term="password"
)

mcp__zoho-projects__search_portal(
  operation="search_project",
  project_id="...",
  search_term="CMS"
)
```

### Step 3: Task Examination

Review full task details, prioritizing:
- SEO Audit tasks
- Kick Off tasks
- Setup/Access tasks

```
mcp__zoho-projects__manage_tasks(
  operation="get",
  task_id="...",
  project_id="..."
)
```

### Step 4: Comment Review

Extract credentials from task comments:

```
mcp__zoho-projects__manage_tasks(
  operation="get_comments",
  task_id="...",
  project_id="..."
)
```

**Important:** Credentials are often shared in task comments when access is provided.

### Step 5: CMS Verification

Test admin URL accessibility:

```
WebFetch: {site_url}/wp-admin
WebFetch: {site_url}/admin
WebFetch: {site_url}/administrator
```

### Step 6: Platform Detection

If credentials not found, identify CMS type:

```
WebFetch: {site_url}/wp-includes/version.php
WebFetch: {site_url}/administrator/manifests/files/joomla.xml
```

## Output Format

| Field | Value |
|-------|-------|
| Project ID | [Zoho Project ID] |
| CMS Platform | WordPress/Shopify/etc. |
| Admin URL | https://example.com/wp-admin |
| Username | [from comments] |
| Password | [from comments] |
| Source | Task #123 comment |

**Note:** For hosting credentials, check Zoho Vault or dedicated credentials storage.

## Common CMS Admin URLs

| Platform | Admin URL |
|----------|-----------|
| WordPress | /wp-admin |
| Shopify | /admin |
| Magento | /admin |
| Joomla | /administrator |
| Drupal | /user/login |
| Squarespace | /config |
| Wix | (via wix.com dashboard) |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Project not found | Try domain without www, alternative spellings |
| No credential tasks | Check Zoho Vault, contact account manager |
| Admin URL blocked | Check if IP whitelist required |
| Credentials invalid | May have been changed, request new access |
