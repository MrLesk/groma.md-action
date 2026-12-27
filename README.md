# groma.md Action

Architecture diffs on your pull requests. Each PR gets one comment with the change counts and a link to an interactive before/after map, with descriptions and source diffs.

See it on the [demo PR](https://github.com/MrLesk/groma.md-action/pull/4).

## Add PR comparisons

For repositories without an existing GitHub Pages site:

1. Commit your Groma architecture (`groma/` or `.groma/`) to your default branch. [New to Groma?](https://github.com/MrLesk/groma.md#get-started)
2. In **Settings → Pages**, set the source to **GitHub Actions**. In a private repository, also set the visibility to **Private** (GitHub Enterprise Cloud).
3. Copy [`examples/pull-request-signal.yml`](examples/pull-request-signal.yml) to `.github/workflows/groma-pr-request.yml` and [`examples/pull-request.yml`](examples/pull-request.yml) to `.github/workflows/groma-pr.yml`. Commit both files to your default branch.

Same-repository PRs targeting the default branch get an automatic comparison with their merge base. The workflows use the built-in `GITHUB_TOKEN`. For a reviewed fork PR, open **Actions → Groma PR comparison → Run workflow** on the default branch and enter the PR number. Run it again after reviewing new commits on that fork.

### Upgrade an existing workflow

GitHub will enforce its default block on `pull_request_target` for affected public repositories on December 2, 2026. Add the request workflow and update the comparison workflow to use the `workflow_run` trigger from the example. Keep your existing output layout, theme, and publisher settings. Commit both workflow changes together to keep automatic previews working without a repository-wide policy exception. See [GitHub's event policy](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target).

An older copy of an example can contain the step `Prepare filtered trust before network steps`, its `- *prepare-trust` line in the `publish` job, and `NODE_OPTIONS: --use-openssl-ca`. They are no longer needed, and you can delete all three together. If this leaves `env:` empty, delete it too. Workflows that still have them keep working.

### Existing Pages sites

Keep your publisher. Run the build Action with `from` and `revision` (check out with `fetch-depth: 0`), then pass its `output` and `summary` to your publisher. The Groma publisher refuses to replace another Pages site.

### What runs on a PR

- `Groma PR request` signals the default-branch comparison workflow with a regular `pull_request` event. It checks out no files and passes no artifacts or permissions to the publisher.
- `compare` resolves the current PR and exact commits through GitHub. It checks out the trusted default branch and fetches the PR commits as Git data. Groma exports both snapshots without loading project plugins, scanning, installing application dependencies, or running PR scripts.
- `publish` receives the selected PR number and exact base commit, deploys the preview to Pages and updates the comment. It skips publication if the PR head or base has changed. Keep PR-supplied commands out of this job.
- Previews stay at `/pr-<number>/architecture/auto/` after the PR closes. They are public unless the repository is private: a private repository needs private Pages visibility, because previews include source code, and the publisher refuses to deploy it to a public site.

## Publish a current map

For a repository without a Pages site, set the Pages source to **GitHub Actions** and copy [`examples/pages.yml`](examples/pages.yml). It exports the committed architecture on each push to the default branch and publishes it at `/architecture/blueprint/`. The map and PR previews share the site on the `groma-previews` branch. Each publication replaces only its own directory. The PR workflow can publish while the map workflow fails, and the site keeps the last published map. The publisher skips builds that are out of date. A private repository needs private Pages visibility, as for PR comparisons.

To add a committed map to a site you already build:

```yaml
- uses: MrLesk/groma.md-action@v1
  with:
    revision: ${{ github.sha }}
    output: site # your built site
    theme: blueprint
```

The Action requires Groma 0.7 or newer. Set `revision` to export one commit without loading the project's plugins. Leave `revision` and `from` unset to scan the checkout before exporting. In scan mode the CLI converts an existing `scanners.json`, restores missing plugins and updates npm scanners to their latest compatible releases. The Action disables background updates in its working copy so the scan and export use the same versions.

## Inputs and outputs

| Input | Default | Meaning |
| --- | --- | --- |
| `groma-version` | `0.7.8` | Groma CLI version; pin it to control reader upgrades |
| `output` | `groma-site` | Website root, relative to the checkout |
| `theme` | `auto` | `auto`, `light`, `dark` or `blueprint` |
| `exclude` | | Extra scan exclusions, one per line. Requires scan mode. |
| `from` | | Earlier commit to compare, with `revision` |
| `revision` | | Commit to export. Add `from` to compare two commits. |

| Output | Meaning |
| --- | --- |
| `output` | Absolute website root |
| `directory` | The map, at `<output>/architecture/<theme>/` |
| `summary` | Comparison JSON with the change counts; empty without `from` |

The default is Groma 0.7.8. `@v1` follows Action releases, which can change that default. Set `groma-version` to an exact release to keep reader upgrades explicit.

The publisher uses `pr-<number>/architecture/<theme>/` for previews. Set `preview-layout: comparison` when calling the publish Action to keep existing `comparison/pr-<number>/<theme>/` links. Keep the existing themes for your map and previews.

To migrate an existing Groma-only Pages site, seed `groma-previews` with the full contents of the current site. Include a root `.groma-previews` file containing the line `Groma PR previews` followed by a newline. Switch from the previous deployment workflow to the Groma publisher once that branch is ready. Sites that also publish other content can keep using their existing publisher.

Both comparison commits must contain architecture that the selected Groma version can read. After a format change, update an older PR from its base branch so its merge base and head use the current format. Choosing a version does not convert committed architecture.
