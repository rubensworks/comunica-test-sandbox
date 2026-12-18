# comunica-test-sandbox

Throwaway sandbox for Phase 0 of the Comunica pull request artifacts plan.

- `.github/workflows/ci.yml` is a stub named `CI` that uploads the Actions artifacts `performance-comparison`, `bundle-size-comparison` and `architecture-impact`, rendered from `fixtures/`.
  A pull request branch with a `stub-architecture.txt` that contains `unchanged` gets the unchanged architecture report, as if its changes were undone.
- `.github/workflows/performance-comment.yml` is a copy of the workflow of comunica/comunica, with the step that publishes each report as a pull request artifact.

List the artifacts of a pull request:

```bash
gh api "repos/rubensworks/comunica-test-sandbox/pulls/NUMBER/artifacts?commit_oid=all" \
  -H "X-GitHub-Api-Version: 2026-03-10"
```
