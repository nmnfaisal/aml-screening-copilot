---
description: Review gate. Check an implemented task, then commit on pass.
---

Dispatch the reviewer agent (read-only) and the test-engineer agent on the task's
diff. The reviewer checks the hard rules, the dependency rule, SOLID, spec
conformance, and clarity. The test-engineer runs the tests and the eval, failing on
any false negative. On pass, dispatch git-steward to commit. On reject, return the
numbered fixes to the specialist.
