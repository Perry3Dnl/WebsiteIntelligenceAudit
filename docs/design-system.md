# Shared design system and CSS rules

**Status:** Confirmed mandatory project rule — 2 January 2027. One visual identity and a reusable design system across every application page. No implementation or final brand palette yet.

## Non-negotiable rule

**Reuse existing shared CSS classes and Blazor components. Do not invent new page-specific styling classes for every page.** Public marketing, legal/help, authentication, customer portal, admin, error pages, reports and all future pages use the same design tokens, shared components and approved styling conventions. Layouts may differ for their purpose (e.g. admin sidebar versus public navigation), but the visual language must not.

## Styling architecture

- Centralize design tokens as CSS custom properties: brand/semantic colors, background/surface, text, borders, typography, spacing, layout widths, radii, shadows, breakpoints, motion and focus. No ad hoc hex colors, spacing values, fonts or breakpoints in individual pages.
- Maintain one shared CSS system, logically organized into tokens, base/reset, layout, components and small reusable utilities. CSS may be split into maintainable shared source files and compiled to shared assets; do not make a stylesheet per route.
- Build reusable Blazor components for buttons, fields, selectors, toggles, dialogs, tables, cards, badges/status, alerts, tabs, progress, report sections, loading/empty/error states, page headers and layout shells. Pages compose those components and shared classes using semantic variants and states; no duplicated markup/styles for each page.
- Proposed example class vocabulary (not an implemented API): `page-container`, `page-header`, `stack`, `grid`, `card`, `card-header`, `btn`, `btn-primary`, `btn-secondary`, `btn-danger`, `form-field`, `input`, `table`, `badge`, `alert`, `status-success`, `status-warning`, `status-error`. Use existing classes before extending the centrally documented set.
- Avoid inline style attributes, per-page embedded style blocks, copied declarations, page/route-specific selector names and per-page Blazor CSS isolation files. Component-specific structural rules are allowed only for a genuinely reusable component, placed in the shared design system and built on the same tokens; never as a loophole for page-specific styling.
- Tailwind CSS remains an optional build-time tool, not permission to create a different design on each page. If retained, configure shared theme tokens and keep recurring visual patterns in reusable components/shared semantic classes; avoid arbitrary values and repetitive ad hoc utility strings in page markup. Plain CSS is sufficient and preferable if Tailwind adds unnecessary complexity. All assets served first-party; no external styling CDN or unexplained telemetry.
- Use accessible semantic HTML, keyboard/focus behavior, labels and meaningful states; consistent readable contrast, responsive layouts and reduced-motion behavior. Status never relies on color alone. Public and protected page shells share components, not authorization rules. Do not reveal protected data through hidden CSS.

## Change and review workflow

1. Check the existing component, class and token catalog before adding a UI element.
2. Compose existing patterns; if no pattern works, extend a generic reusable component/class centrally with documented purpose and state variants. Update shared examples/registry; do not create a page-specific duplicate.
3. Review the change across public, customer and admin shells at representative viewport sizes; test keyboard access and error/loading/empty states. Validate report-card visibility and accessibility; screen captures and exports must preserve real data and limitations.
4. Check for duplicate styles, per-page CSS, inline declarations and unapproved arbitrary values during code review and automated checks where practical. Central theme changes should update all affected pages together.

The final palette, typography, brand, illustration choices and exact component APIs are still open. The existing report-card mockup remains a historical reference, not a second style system or an actual result.
