# ClawHub design audit

- Carapace: `v0.6.1`
- ClawHub commit: `bc4b1ec8f3cf56fa8729002fd9ab1e7a41ddd9ba`
- Comparison base: `4117154ecac49bd054026f1cf6ae4278b6eff72a`
- Generated: 2026-08-25T19:53:00.788Z
- Validation: passed

## Summary

- Errors: 0
- Warnings: 3
- Informational: 0
- Safe source fixes: 0

## Validation

- `bun run test:ui-contract`
- `bun run ci:static`
- `bun run ci:unit`
- `bun run ci:types-build`
- `bun run ci:playwright-smoke`

## Rendered routes

- `/`
- `/skills`
- `/plugins`

## Findings

### WARNING: `a11y/focus`

- Evidence: [src/components/Footer.tsx](../../src/components/Footer.tsx#L245)
- Kind: mechanical
- Finding: Footer column headings are always rendered as buttons, but clicks only do anything when isMobile is true, leaving focusable no-op controls on desktop.
- Remediation: Render noninteractive heading text on desktop or make the controls inert outside the mobile accordion state while preserving the mobile aria-expanded behavior.
- Contract: `openclaw-design-audit/references/rubric.md#a11yfocus`

### WARNING: `component/state`

- Evidence: [src/components/HomePopularPublishersSection.tsx](../../src/components/HomePopularPublishersSection.tsx#L51)
- Kind: mechanical
- Finding: The Official creators section initializes with no loading state and renders an empty viewport until publishers arrive; the supplied home screenshots show the heading/link followed by a blank section in light and dark mobile/desktop.
- Remediation: Add a narrow loading or empty state using existing local skeleton/list patterns, or defer rendering the section until content is available.
- Contract: `openclaw-design-audit/references/rubric.md#componentstate; openclaw-marketing-pages/references/page-patterns.md#structure`

### WARNING: `component/state`

- Evidence: [src/routes/skills/-useSkillsBrowseModel.ts](../../src/routes/skills/-useSkillsBrowseModel.ts#L217)
- Kind: mechanical
- Finding: /skills can remain in a full-page skeleton state when the canonical Trending request is slow or never settles; the real-browser screenshots show only skeleton rows in both themes and both viewports.
- Remediation: Pass an abort signal or client-side timeout to the canonical trending fetch and transition to the existing unavailable/empty state instead of leaving isLoadingSkills true indefinitely.
- Contract: `openclaw-design-audit/references/rubric.md#componentstate`
