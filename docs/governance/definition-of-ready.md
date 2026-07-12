# Definition of Ready

An issue is ready for agent execution when:

- It has a task identifier.
- The goal is clear.
- Acceptance criteria are testable.
- In-scope and out-of-scope items are listed.
- Dependencies and required artifacts are identified.
- Expected files or areas are named.
- Architecture and security constraints are stated.
- It has `status:ready-for-agent`.
- It can be executed without chat history.

Issues that do not meet these criteria must use `status:needs-context` or `status:blocked`.
