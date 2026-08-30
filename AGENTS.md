---
summary: Public nurse-first KiDit bookmarklet and static installation site.
owner: copper
---

# kidit-helper

A self-contained browser bookmarklet that enhances the native KiDit transfer-hospital selector.
This repository is independent community software, not an official KiDit or Taiwan Society of
Nephrology product.

## Authority and scope

- `src/bookmarklet.js` is the sole source of runtime behavior.
- `scripts/build.mjs` produces the committed `docs/` and `dist/` artifacts.
- `package.json` owns the package version and executable test commands.
- The supported behavior is limited to the native `TurnHospital` selector on the exact governed
  KiDit edit form. Any scope expansion requires separate owner approval and evidence.
- Preserve native controls, exact option values, blank semantics, KiDit change events, and
  manual save.
- Fail closed unless the expected host, numeric edit path, form action, and target control match.
- A valid empty or dynamically inserted selector is not schema drift; remain inactive until its
  native options are available.

## Privacy and safety

- No remote code, network calls, telemetry, persistence, cookies, or automatic form submission.
- Never add patient data, credentials, session material, identifiers, or clinical screenshots to
  the repository, issues, fixtures, or tests.
- Public issue examples use synthetic data only. Private vulnerability reports follow
  `SECURITY.md`.
- User-facing text is Traditional Chinese; code and machine-facing instructions are English.

## Read route

- User installation and behavior: `README.md`.
- Privacy promises: `PRIVACY.md`.
- Vulnerability reporting and supported safety behavior: `SECURITY.md`.
- Runtime implementation: `src/bookmarklet.js`.
- Build contract: `scripts/build.mjs` and `site/`.
- Static acceptance: `tests/static.test.mjs`.

## Verification and release

1. Run `npm test`.
2. Require a clean generated-artifact diff for `docs/` and `dist/`.
3. Validate changed behavior without real patient data before release.
4. Keep source, package version, generated installation surfaces, and release tag consistent.
5. Verify the public installation surface after an authorized release; a repository test alone
   is not deployment proof.
