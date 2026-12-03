---
status: accepted
---

# The Run Record is the seam between a Verification Layer and its view

`/cross-verification` runs in projects with any test framework, but its `Layer View` and `Layer Snapshot` ship with the skill. We put one standard file between them, the `Run Record`, written by a small runner the Verification Handler adds to each project in that project's own framework, and the view reads only that file plus the `Coverage Maps`. A `Check`'s `Area` and requirement live in the `Coverage Map`, which keeps one fixed Markdown table shape the view can read, rather than in a second index file that could drift from it.

## Considered Options

- **The view reads each framework's own output (JUnit XML, pytest JSON, unittest text).** Every new framework would mean new parsing code in the skill, and none of those formats carries the plain-words message, `Evidence` path or file state the view needs.
- **A separate JSON index next to each Coverage Map.** Easier to parse, but two sources for the same facts drift; the judge already reads the Markdown map.
