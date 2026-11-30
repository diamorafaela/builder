# DiamoERP releases

The `Release` workflow runs after pushes to `diamoerp`. It also supports manual runs on that branch.
For manual runs to appear in GitHub Actions, the default branch must contain the workflow.

## Versions

`python-semantic-release` updates `tool.diamoerp_release.version` in `pyproject.toml`.
It creates a `diamoerp-v{version}` tag, a changelog, and a GitHub release.
The initial value, `0.0.0`, starts an independent release history for the fork.
Builder keeps its upstream version in `builder/__init__.py`.

Use conventional commit messages. `fix:` and `perf:` produce patch releases.
`feat:` produces minor releases. Breaking changes follow the semantic-release version rules.
Merge commits are ignored. Use a conventional title when squash-merging a pull request.

## Marketplace

After a new release, a local job checks out the private `diamorafaela/marketplace` repository at `diamoerp`.
GitHub does not allow this public repository to call a reusable workflow in a private repository.
The job runs the registry's `tools/add_release.py` script with `MARKETPLACE_PR_TOKEN` access.

It submits the release commit for `builder`, branch `diamoerp`, channel `stable`.
The registry records the upstream version and the separate `diamoerp_version`.
The job opens a pull request against `apps/builder.json`. Review and merge that pull request to publish the entry.
The existing `master` entry remains a separate registry entry.

## Secrets

- `GH_TOKEN`: a token with access to push release commits and tags, and create releases in `diamorafaela/builder`.
- `MARKETPLACE_PR_TOKEN`: a token with Contents and Pull requests write access to `diamorafaela/marketplace`.

Repository rules must allow the release token to push to `diamoerp`.
The fork workflow does not use `RELEASE_TOKEN`.

The upstream release and release-notes workflows run only in `frappe/builder`.
The upstream Docker workflow skips `diamoerp-v` tags.

## Validation

Run `actionlint` on the changed workflows.
On a checkout of `diamoerp` with full history, run:

```sh
uvx --from 'python-semantic-release==10.6.1' --with 'gitpython<3.1.60' \
  semantic-release --noop version
```

The dry run must select `diamoerp`, use the `diamoerp-v` tag format, and avoid pushes.
After the first release, check the release commit and the marketplace pull request.
