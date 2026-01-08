# Responsive Design Check

## Purpose

Evaluate website responsiveness across desktop, tablet, and mobile viewports using MCP browser tools.

## Testing Viewports

| Device | Width | Height |
|--------|-------|--------|
| Desktop | 1440px | 900px |
| Tablet | 768px | 1024px |
| Mobile | 375px | 667px |

## Workflow

### Step 1: Navigate to Target URL

Use Playwright MCP to open the website.

### Step 2: Test Desktop Viewport (1440x900)

1. Set viewport to 1440x900
2. Capture accessibility snapshot
3. Document navigation structure
4. Note layout (multi-column expected)

### Step 3: Test Tablet Viewport (768x1024)

1. Resize to 768x1024
2. Capture accessibility snapshot
3. Check navigation collapse behavior
4. Note layout changes

### Step 4: Test Mobile Viewport (375x667)

1. Resize to 375x667
2. Capture accessibility snapshot
3. Verify hamburger menu appears
4. Note single-column stacking

## Key Elements to Evaluate

| Focus Area | Desktop | Tablet/Mobile |
|------------|---------|---------------|
| Navigation | Full menu visible | Hamburger menu collapse |
| Layout | Multi-column | Single-column stacking |
| Device Indicator | Optional | Should show viewport type |
| CTAs & Forms | Visible | Remain accessible |

## Output Format

| Viewport | Status | Navigation | Layout | Issues |
|----------|--------|------------|--------|--------|
| Desktop (1440x900) | Pass/Fail | Full menu | Multi-column | Notes |
| Tablet (768x1024) | Pass/Fail | Collapsed/Full | Adapted | Notes |
| Mobile (375x667) | Pass/Fail | Hamburger | Single-column | Notes |

## Common Issues

| Issue | Likely Cause |
|-------|-------------|
| Navigation not collapsing | CSS breakpoint mismatch |
| Horizontal scrolling | Fixed-width elements |
| Text too small on mobile | No responsive font sizing |
| Buttons too close together | Touch target sizing |

## Performance Note

Using accessibility snapshots instead of screenshots enables faster analysis - typically 3 viewport tests complete in ~30 seconds.

## Recommendations

- Ensure touch targets are at least 44x44px
- Test interactive elements at each viewport
- Verify forms remain usable on mobile
- Check that images scale appropriately
