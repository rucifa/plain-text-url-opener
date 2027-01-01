# Tests

This directory preserves release-validation evidence for Plain Text URL Opener.

## Two separate concepts

### Regression Fixture

The canonical browser-facing test specification is the repository root `index.html` (Regression Fixture v1.5).

The fixture defines expected behavior. It is intentionally independent from userscript release versions and must not be edited merely to make a current implementation pass.

### Acceptance Reports

### Current Fixture evidence

- `acceptance/fixture-v1.5.md` — BR-boundary specification, exact preservation gate and v1.0.12 Reproduce result.

- `acceptance/fixture-v1.4.md` — Fixture v1.4 specification / preservation gate for Defanged URL override interactions, including the v1.0.11 Reproduce result.
- `acceptance/fixture-v1.3.md` — Fixture v1.3 preservation gate plus full native-mouse Chromium and Firefox validation (171 / 171 PASS in each browser).

### Current release evidence

- `acceptance/v1.0.13.md` — Mobile01 BR-boundary bug fix, full Fixture v1.5 native browser regression, parser differential, security and bounded-performance evidence.

- `acceptance/v1.0.12.md` — Defanged URL explicit override implementation, Firefox Ctrl-double-click compatibility, full Fixture v1.4 cross-browser regression, and modifier security probes.
- `acceptance/v1.0.11.md` — bounded Cross-TextNode safety / popup isolation hardening acceptance with fresh Chromium 140 + Firefox 141 full-fixture validation.
- `acceptance/v1.0.10.md` — icon compression / metadata-only release acceptance, including exact-byte identity and cross-browser userscript-manager rendering checks.
- `acceptance/v1.0.9.md` — Chromium + Firefox integration, security, iframe, SPA, Shadow DOM, editable-control, reinjection, and bounded-performance smoke audit.

`tests/acceptance/` contains version-specific test results. These reports record what a particular release actually passed, failed, fixed, or intentionally left outside scope.

A future regression should therefore be handled as follows:

1. Keep the fixture expectation unchanged if the specification is unchanged.
2. Record the release's actual PASS/FAIL result in its acceptance report.
3. Fix the userscript if the implementation violates the fixture.
4. Change the fixture only for a confirmed fixture error or an intentional product-specification change.

## Current fixture scope

Fixture v1.5 contains 182 cases across 21 sections and defines 187 expected browser interactions. It preserves all 176 Fixture v1.4 cases and expected results byte-for-byte and adds six HTML BR-boundary cases (nine interactions), including normal single, double and nested breaks plus negative controls. v1.0.13 passes all 187 interactions on Chromium 151 and Firefox 153.

Parser fuzzing, lifecycle/reinjection, popup safety, opener isolation, and detailed performance measurements remain separate automated acceptance layers rather than browser-fixture content.
