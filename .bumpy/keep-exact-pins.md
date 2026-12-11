---
'@varlock/bumpy': patch
---

`bumpy version` keeps exact-version pins exact when it updates an internal dependency. A dependency like `"core": "1.2.0"` or `"core": "workspace:1.2.0"` now becomes `"1.3.0"` or `"workspace:1.3.0"` instead of a caret range, like Changesets does. In `in-place` protocol resolution (and for custom publish commands), `workspace:*` is now published as the exact version, the way pnpm resolves it at pack time, instead of a caret range.
