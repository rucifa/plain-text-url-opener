# Regression Fixture v1.5 — BR-boundary specification and preservation

## Spec (product behavior, independent of runtime)

A complete HTTP(S) URL in one TextNode must be independently detected, highlighted, opened and selected when separated from the next URL by a normal rendered, in-flow HTML BR. BR is a token boundary, not cross-TextNode URL reconstruction. Hidden breaks and breaks outside the normal inline text flow must not bypass truncated-URL protection; text continuing before a break must still be checked. Ambiguous layout remains conservative.

## New fixed cases

| ID | Expected interactions | Specification |
|---|---:|---|
| dom-br-single | 2 | Two complete URLs, ordinary single BR |
| dom-br-double | 2 | Author's Mobile01 minimal HTML, two independent URLs |
| dom-br-nested | 2 | BR inside a normal inline wrapper |
| dom-br-hidden | 1 | No open of truncated first URL |
| dom-split-before-br | 1 | No open of truncated first URL before its continuation and BR |
| dom-br-out-of-flow | 1 | No open of truncated first URL across an absolutely positioned BR wrapper |

The three two-URL cases use the existing multi-URL expectation format. The negative cases operate on the first TextNode. No historical row or expectation changed.

## Preservation

- v1.4: 176 cases / 178 interactions, 20 sections.
- v1.5: 182 cases / 187 interactions, 21 sections.
- Exact comparison of the serialized 176 existing `tr[data-case-id]` rows: **PASS**.
- Remove section 21 and its navigation entry, revert only version and case-count labels: **byte-for-byte identical** to v1.4, SHA-256 `0e6558ab6a6aabded8b9760a41735d3c8afb14ecc73aa1ad3217347aa7546d82`.

## Reproduce on Stable v1.0.12

Chromium 151.0.7922.34 and Firefox 153.0: **6 / 9 PASS** on the new subset in each browser. The first URL of each of the three positive BR cases failed hover, native double-click and complete selection; the second URLs and all three negative controls passed. These three expected failures are Product Bugs, not harness or infrastructure failures. v1.0.12 parsed the complete first URL correctly but concatenated the next line in its sibling split guard and returned a false positive. The expected results are fixed before implementation.

See [v1.0.13 Acceptance Report](v1.0.13.md) for the implementation and full acceptance results.
