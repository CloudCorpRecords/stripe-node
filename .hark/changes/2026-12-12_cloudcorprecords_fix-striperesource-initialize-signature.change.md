---
title: Fix `StripeResource.initialize` type error with `strictNullChecks` off and `strictFunctionTypes` on
semver_level: patch
---

`StripeResource.initialize` declared its deprecated second parameter as `never`, which is not assignable to the `StripeResourceObject` base signature `(...args: any[]) => void` when `strictNullChecks` is `false` and `strictFunctionTypes` is `true` (TS2416). The parameter is now typed `unknown`, which the base signature accepts. Runtime behavior is unchanged, and the constructor still rejects a second argument.
