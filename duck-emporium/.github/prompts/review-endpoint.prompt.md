---
name: review-endpoint
description: Review one API endpoint without changing code.
---
Review the `${input:endpoint}` endpoint in this project.

1. Find its route, domain logic, error mapping, and tests.
2. Check whether success responses, validation failures, and domain errors are covered.
3. Report findings with file references, ordered by severity.
4. Do not edit any files or run the full test suite.