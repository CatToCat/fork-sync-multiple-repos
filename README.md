# fork-sync-multiple-repos

[![SYNC_REPO_EVERYDAY](https://github.com/CatToCat/fork-sync-multiple-repos/actions/workflows/multiple-repo-sync.yml/badge.svg)](https://github.com/CatToCat/fork-sync-multiple-repos/actions/workflows/multiple-repo-sync.yml)

Sync multiple `OrekiYuta/*` repositories to `CatToCat/*` on a schedule.

## How it works

The sync logic (clone upstream branch + force/tags push to target) is **inlined**
directly in the workflows as a shell step, so there is no dependency on any
external action (previously `CatToCat/github-forks-sync-action`).

- `.github/workflows/multiple-repo-sync.yml` — syncs every repo listed in the
  matrix, on a schedule and on push to `master`.
- `.github/workflows/single-repo-sync.yml` — single-repo template (triggers
  commented out / disabled).

To add a repo, append an entry to the `matrix.repo` list in
`multiple-repo-sync.yml`:

```yaml
- { upstream: "OrekiYuta/<repo>", target: "CatToCat/<repo>", upstream_branch: "main", target_branch: "main" }
```

Requires the `GH_PERSONAL_ACCESS_TOKEN` secret (a PAT with `repo` scope).
