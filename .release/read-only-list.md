---
bump: patch
---
`isReadOnly` is now false for `bd dep`, `bd sql` and `git symbolic-ref`, because each of them can write. The allowlists are unchanged.
