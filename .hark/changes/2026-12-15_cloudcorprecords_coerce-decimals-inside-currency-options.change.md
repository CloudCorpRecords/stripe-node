---
title: Coerce `Decimal` values inside `currency_options`
semver_level: patch
---

`Decimal` values inside `currency_options` (including `tiers`) are now coerced on requests and responses. The generated schemas describe `currency_options` as an array even though it is a map keyed by currency code, so the coercion layer skipped it; values under a plain object are now coerced against the element schema.
