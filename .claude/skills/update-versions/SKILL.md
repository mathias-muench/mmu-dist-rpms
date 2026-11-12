---
name: update-versions
description: Update the versions od dist rpms to the latest upstream release
---

# Update Versions

Updates the versions od dist rpms to the latest upstream release.

## When to use this skill

Binaries in upstream (mostly github artifacts) have new releases and the user wants to use them via yum/dnf.

## Workflow

1. **Find all latest release pages** in the URL fields of all rpm spec files.

   Resolve the latest tag from the redirect, e.g.
   `curl -sI https://github.com/OWNER/REPO/releases/latest | grep -i '^location'`.

2. **Update the version field in all rpm spec files accordingly**

   Reset `Release` to 1 on a version bump.

3. **Verify rpm spec files** are still syntactically correct:
   `for f in *.spec; do rpmspec -P $f >/dev/null && echo ok $f; done`
