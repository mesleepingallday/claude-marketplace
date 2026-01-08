# Business Trust Pages Audit

## Purpose

Check website compliance with essential trust-building pages using MCP browser tools.

## Target Pages

| Page | Purpose |
|------|---------|
| Privacy Policy | Legal compliance, data handling transparency |
| Terms & Conditions | Legal protection, usage rules |
| About | Company/organization background |
| Contact | Communication channels |
| Team | Human connection, credibility |
| Testimonials | Social proof |
| FAQs | Common questions answered |

## Workflow

### Step 1: Navigate to Homepage

Use Playwright MCP to navigate to the target website.

### Step 2: Capture Accessibility Snapshot

Get page structure to identify navigation elements.

### Step 3: Check Footer Section

Footer section (`contentinfo` in snapshot) usually contains Privacy and Terms links.

### Step 4: Check Navigation Menus

Open navigation menus to find About, Contact, Team pages.

### Step 5: Test Common URL Patterns

For each page type, test common URL patterns:

**Privacy Policy:**
- `/privacy-policy`
- `/privacy`
- `/legal/privacy`

**Terms & Conditions:**
- `/terms-and-conditions`
- `/terms`
- `/legal/terms`

**About:**
- `/about`
- `/about-us`
- `/company`

**Contact:**
- `/contact`
- `/contact-us`
- `/get-in-touch`

**Team:**
- `/team`
- `/our-team`
- `/about/team`

**Testimonials:**
- `/testimonials`
- `/reviews`
- `/customer-stories`

**FAQs:**
- `/faq`
- `/faqs`
- `/frequently-asked-questions`

## Output Format

| Page Type | Status | URL |
|-----------|--------|-----|
| Privacy Policy | Found/Missing | URL if found |
| Terms & Conditions | Found/Missing | URL if found |
| About | Found/Missing | URL if found |
| Contact | Found/Missing | URL if found |
| Team | Found/Missing | URL if found |
| Testimonials | Found/Missing | URL if found |
| FAQs | Found/Missing | URL if found |

## Recommendations

Sites missing About or Team pages should consider creating them to:
- Strengthen credibility signals
- Establish human connection with visitors
- Improve trust factors for SEO
