---
name: fix-release-issues
description: >-
  Use this skill when the user asks to fix open release or build failure issues
  created by .github/workflows/release.yml, repair broken patches against a new
  upstream modrinth/code release tag, or make sure the latest offline release builds.
---

# Fix Release Issues

Fixes open GitHub issues opened by `.github/workflows/release.yml` when a new
upstream `modrinth/code` release breaks patch application or the CI build/release
pipeline. The goal is to get the latest release building and published cleanly.

> **Important:** Do **not** commit, push, or close any GitHub issues. The user handles all commits, pushes, and issue closing manually.

## 1. Check Open Issues and Failed Runs

1. List open issues in the repository:
   ```bash
   gh issue list --state open --json number,title,body,url
   ```
2. For each relevant issue created by `release.yml`:
   - `Patches no longer apply to upstream <tag>` — the `check` job failed while applying `patches/*.patch`.
   - `Build failed for <tag>` — the `build` (`linux-x64`, `windows-x64`, `macos-universal`) or `release` job failed.
3. Extract the GitHub Actions run ID from the issue body and inspect the failed logs:
   ```bash
   gh run view <run-id> --log-failed
   ```
4. Confirm the latest upstream release tag (matching `^v[0-9]+\.[0-9]+\.[0-9]+$`, non-draft, non-prerelease):
   ```bash
   gh api "repos/modrinth/code/releases?per_page=30" --jq \
     '[.[] | select(.draft == false and .prerelease == false and (.tag_name | test("^v[0-9]+\\.[0-9]+\\.[0-9]+$")))][0].tag_name'
   ```
   Check whether the corresponding `<tag>-offline` release already exists in this repo (`gh release view <tag>-offline`).

## 2. Reproduce and Fix the Failure

Keep all patches in `patches/` using LF line endings (`.gitattributes` sets `patches/*.patch -text` and CI forces `core.autocrlf false` / `core.eol lf`).

### If patches fail to apply (`check` job)

1. Clone the target upstream tag into a temporary directory outside the repo:
   ```bash
   git clone --depth 1 --branch <tag> https://github.com/modrinth/code.git /tmp/modrinth-upstream-<tag>
   ```
2. Configure LF endings in the clone and apply `patches/*.patch` in order:
   ```bash
   cd /tmp/modrinth-upstream-<tag>
   git config core.autocrlf false
   git config core.eol lf
   for p in "<repo-path>"/patches/*.patch; do
     echo "Checking $p"
     git apply --check --3way "$p"
     git apply --index --3way "$p"
   done
   ```
3. Inspect the failing patch and resolve conflicts against the upstream code. Preserve the existing patch intent and numbering (`0001-...`, `0002-...`, etc.).
4. Regenerate the updated patch file(s) from the clean diff (e.g., `git diff --cached` or `git format-patch` matching the existing patch format) back into `patches/`.

### If the build or release fails (`build` / `release` job)

1. Identify which matrix target(s) failed (`linux-x64`, `windows-x64`, `macos-universal`) or whether `release` failed.
2. Read the exact compiler/bundler/workflow error from `gh run view <run-id> --log-failed`.
3. Update the affected patch(es) in `patches/` (if upstream changed an API, type, or file layout) or update `.github/workflows/release.yml` (if it is a CI/tooling/dependency issue).

## 3. Verify Locally

From a **fresh** clone of `<tag>` (or reset working tree), verify every patch applies cleanly in exact CI order:

```bash
rm -rf /tmp/modrinth-verify-<tag>
git clone --depth 1 --branch <tag> https://github.com/modrinth/code.git /tmp/modrinth-verify-<tag>
cd /tmp/modrinth-verify-<tag>
git config core.autocrlf false
git config core.eol lf
for p in "<repo-path>"/patches/*.patch; do
  echo "Applying $p"
  git apply --check --3way "$p"
  git apply --index --3way "$p"
done
```

Clean up `/tmp/modrinth-upstream-<tag>` and `/tmp/modrinth-verify-<tag>` once done.

## 4. Hand Off for Commit, Push, and CI Run

Do **not** run `git commit`, `git push`, or `gh workflow run release.yml` (CI runs from the pushed branch, not local uncommitted changes).

1. Run `git status` and `git diff` to double-check that only the intended patch/workflow changes are present and properly formatted.
2. Make sure any temporary clones in `/tmp` are cleaned up.

## 5. Report Back (Do Not Commit, Push, or Close Issues)

Provide a concise summary including:
- Which open issue(s) were addressed (with numbers/titles)
- What caused the failure and which patch/workflow files changed
- Confirmation that all patches apply cleanly to `<tag>` locally (and any other verification performed)
- A reminder that the changes are uncommitted, no push was made, and the issue(s) were left open so the user can commit, push, let/trigger `release.yml` to publish `<tag>-offline`, and close the issue(s) manually
