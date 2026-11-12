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
   Exception: `kustomize-dist` is not taken from its own latest release, see step 3.

2. **Update the version field in all rpm spec files accordingly**

   Reset `Release` to 1 on a version bump.

3. **Pin kustomize to the version flux uses**

   `kustomize-dist` must match the kustomize inside the flux kustomize-controller, so
   CLI builds and flux reconciliation behave the same.

   1. Take the new `Version` of `flux-dist.spec` (flux2 tag `vX.Y.Z`).
   2. Find the kustomize-controller version it ships: the `fluxcd/kustomize-controller/api`
      line in `https://raw.githubusercontent.com/fluxcd/flux2/vX.Y.Z/go.mod`
      (also named on the flux2 release page).
   3. Read `https://raw.githubusercontent.com/fluxcd/kustomize-controller/<that tag>/go.mod`
      and look for the comment `// Pin kustomize to vA.B.C`. The `replace` below it
      (`sigs.k8s.io/kustomize/api => ... v0.N.M`) is what is really built; the `require`
      lines for `sigs.k8s.io/kustomize/api` and `kyaml` are overridden by it and must not be used.
   4. Set `Version` in `kustomize-dist.spec` to `A.B.C` and confirm the asset exists:
      `curl -sI https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2FvA.B.C/kustomize_vA.B.C_linux_amd64.tar.gz`
      must answer 302.

4. **Verify rpm spec files** are still syntactically correct:
   `for f in *.spec; do rpmspec -P $f >/dev/null && echo ok $f; done`
