---
title: Reject dot segments separated by backslashes in `validatePath`
semver_level: patch
---

`validatePath` now rejects `.` and `..` segments separated by a backslash or its encoded form (`%5C`), matching how WHATWG URL parsing treats a backslash as a path separator. Previously a dot segment split by backslashes passed validation and could normalize to a different endpoint.
