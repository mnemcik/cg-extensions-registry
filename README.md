# cg-extensions-registry

The central catalogue of installable [Consigliere](https://github.com/mnemcik/consigliere)
extensions. As of `cg` v1.6.0, installs are fully qualified: `cg extension install cg/<name>`
resolves `<name>` in this registry (the built-in `cg` alias points here), then clones the
extension's own repo. Bare names are rejected.

This registry is deliberately a **separate repo** from `cg` so the catalogue can
grow without a `cg` binary release.

## What's here

| File | Purpose |
|------|---------|
| [`index.json`](index.json) | The catalogue — a versioned array of extension entries. |
| [`schema/index.schema.json`](schema/index.schema.json) | JSON Schema for `index.json`. |
| [`schema/cg-extension.schema.json`](schema/cg-extension.schema.json) | JSON Schema for an extension's `cg-extension.json` manifest (v1, and v2 from cg 2.0). |

## Adding your extension

1. Publish your extension repo with a `cg-extension.json` at its root (see the
   [authoring guide](https://github.com/mnemcik/consigliere/blob/main/EXTENSIONS.md)).
2. Tag a release.
3. Open an issue in [cg-extensions](https://github.com/mnemcik/cg-extensions/issues),
   then a PR here that says `Fixes mnemcik/cg-extensions#NNN` and adds an entry to
   `index.json` (see [How a PR gets to merge](#how-a-pr-gets-to-merge)):

   ```json
   {
     "name": "your-ext",
     "description": "One-line summary",
     "repo": "https://github.com/you/cg-ext-your-ext",
     "latestVersion": "0.1.0",
     "manifestUrl": "https://raw.githubusercontent.com/you/cg-ext-your-ext/main/cg-extension.json"
   }
   ```

Entries are validated against `schema/index.schema.json`. `name` must be unique
and match `^[a-z0-9-]+$`.

## How a PR gets to merge

This registry follows the `cg-extensions` flow: see
[How a PR gets to merge](https://github.com/mnemcik/cg-extensions#how-a-pr-gets-to-merge)
in its README for the roles (author, maintainer, reviewers) and the impact review.
Every change starts as an issue, adding an extension included. Registry issues are
filed in [cg-extensions](https://github.com/mnemcik/cg-extensions/issues), so a
registry PR says `Fixes mnemcik/cg-extensions#NNN`.

Here the required check is **`impact-review`**, a commit status on the PR's head
commit. The maintainer sets it on this repository after the impact review, through a
GitHub App of their own; branch protection accepts it from no other source. Until it
is `success`, the PR can't merge. A status belongs to one commit, so a push,
including an update from `main`, needs a new review.

**A security check** is part of the maintainer's review for changes to:

- **`schema/`**, which describes what an index entry and an extension manifest may
  contain, and so what installs. It gets the manifest and schema checks: contribution
  points that run without the user typing a command, and schema changes that loosen
  what installs.
- **Workflows**, if any are added under `.github/`. They get the workflow checks:
  triggers that run with secrets or a write token on untrusted refs, and no checkout of
  a PR's head under them; explicit, minimal `permissions:` per workflow or job;
  untrusted event fields never interpolated into `run:`; secrets kept out of logs,
  artifacts and caches; job names that collide with required checks (`impact-review`
  above all). A major-version action tag is acceptable; a new third-party action, or a
  change of an action's owner, gets the who-owns-it check: who owns the action and
  where it comes from.
- **Entries whose source moves to a different owner**: a change that points an existing
  or previously listed `name` at a different owner (a different account or host) through
  its `repo`, `path` or `manifestUrl`. Removing an entry and adding the same `name` back
  under another owner counts as one such change. It gets the same who-owns-it check: who
  owns the new source and where it comes from.

Findings are named by class and fix, never as a reproduction. Any other change that
only adds, edits or removes entries in `index.json` gets no security check: its review
is the impact review, and the [Trust model](#trust-model) below stands.

Differences from `cg-extensions`:

- no `specs/` folder: the issue's agreement comment is the spec;
- no approving review is required;
- no PR template;
- no Impact Review workflow, so the maintainer sets the status on every PR, bot PRs
  included.

## Trust model

The registry is curated by PR. The review of an entry (the impact review) doesn't
vet an extension's code or its owner, beyond the who-owns-it check when an entry's
source moves to a different owner. Consigliere v1 does **not** sign or verify
extensions — installing one runs its contributions against your workspace.
Install only extensions you trust.
