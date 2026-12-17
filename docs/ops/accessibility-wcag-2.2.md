# Console accessibility — WCAG 2.2 AA

The console target is **WCAG 2.2 Level AA**. Automated axe checks are useful coverage, not a conformance claim by themselves. A release candidate needs both automated results and a focused manual review before claiming conformance.

## Automated coverage

Run the console’s existing Playwright accessibility specs and retain their JUnit/report evidence. Tests must not use blanket rule disables or hide new violations behind snapshots. Existing component/unit accessibility tests remain in `inari-ui`; the release gate does not create a second accessibility framework.

New or changed pages need keyboard and meaningful-semantics assertions in the owning suite. Visual snapshots do not prove accessible names, contrast, focus order, or screen-reader behavior.

## Manual WCAG 2.2 checklist

Review each changed critical path with keyboard only, a screen reader, zoom/reflow, and high-contrast settings:

- **Keyboard and focus:** every action is reachable and operable without a pointer; focus order is logical and focus is visible. Focused elements are not entirely hidden by sticky headers, dialogs, or toasts (2.2 Focus Not Obscured).
- **Dragging and pointer input:** menus, tabs, dialogs, and drag interactions have single-pointer alternatives. Click/tap targets meet the 2.2 minimum size and spacing expectations unless a documented exception applies.
- **Forms and errors:** labels, instructions, required state, and errors are programmatically associated and announced; authentication does not create a cognitive-function barrier without an accessible alternative (2.2 Accessible Authentication).
- **Names and structure:** headings, landmarks, buttons, links, tables, and ARIA roles expose correct names, states, and relationships. Icon-only controls have accessible names.
- **Presentation:** text and meaningful icons meet AA contrast; content works at 200% text zoom and 400% browser zoom/reflow without two-dimensional scrolling except for inherently two-dimensional content.
- **Motion and status:** loading, save, and async errors are announced without unexpected focus theft or content jumps; animations do not block operation.
- **Consistent help and navigation:** help, settings, tenant switching, and repeated navigation are consistent. Do not add redundant-entry traps or inconsistent tenant-scoped actions.

## Release handling

- Block a Release PR on new **A/AA** failures in changed paths. Record the criterion, affected control, reproduction, owner, and fix.
- Do not use an expiry or quarantine label to hide a legal/accessibility obligation. Any exception must cite the exact WCAG criterion and reason.
- Attach automated evidence and the manual checklist result to the candidate review. If the manual review was not performed, say “WCAG 2.2 AA assessment incomplete”; do not claim full conformance.
