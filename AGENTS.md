# AGENTS.md

## Quick Commands

```bash
gh infra validate github/                  # Validate manifests (what CI runs)
gh infra plan github/                      # Dry-run: show what would change
gh infra plan github/ --diff               # Dry-run with inline file diffs
gh infra plan github/ -r wpfleger96/<repo>  # One repo; -r needs owner/name (a bare name matches nothing)
gh infra apply github/ --auto-approve      # Apply (auto-runs on push to main)
gh infra apply github/ --force-secrets     # Re-apply secrets (values can't be diffed)
./actionlint <file.yml>                    # Lint a specific workflow template
```

> **Local gh-infra binary:** Build the same ref CI builds (a release tag or `dev` SHA, pinned in `.gh-infra-ref`). The local checkout sits on `main`, so check out the ref explicitly:
> `cd ~/Development/gh-infra && git fetch origin --tags && git checkout "$(cat ~/Development/github-config/.gh-infra-ref)" && go build -o gh-infra ./cmd/gh-infra/`
> The build needs the Go version in gh-infra's `go.mod`; an older local Go downloads it automatically unless `GOTOOLCHAIN=local`.

## Managed Repos

| Repo | Visibility | Tier | FileSet overrides |
|------|-----------|------|------------------|
| ai-agent-rules | public | Full (CI+Deps+Release+Publish) | — |
| claude-code-status-line | public | Full (CI+Deps+Release+Publish) | — |
| pagerduty-mcp-server | public | Full (CI+Deps+Release+Publish) | — |
| JamBot | public | CI (CI+Deps+Justfile) | — |
| github-config | public | Self (CI self-managed; source only) | — |
| SNORE | public | CI+Deps+Justfile+Hooks+Release | `vars: web: "ui", web_pm: "pnpm"` on shared-ci.yml + Justfile; `e2e: "true"` on shared-ci.yml; `manual_only: "true"` on shared-release.yml |
| shell-configs | public | CI+Deps+Justfile+Hooks+Release | `vars: shell: "true"` on shared-ci.yml + Justfile; `e2e: "true"` on shared-ci.yml |
| meowdb | public | CI+Deps+Justfile+Hooks+Release | — |
| buzz-plugins | public | Deps (CI self-managed) | — |
| recall | private | CI (CI+Deps+Justfile) | `vars: git_identity: "true"` on shared-ci.yml |
| homelabconfigs | private | Deps (CI + Justfile self-managed) | — |
| syncify | private | CI+Deps+Hooks (Justfile self-managed) | `vars: web: "ui/web", web_pm: "npm"` on shared-ci.yml |
| envsync | private | CI (CI+Deps+Justfile+Hooks) | `vars: system_packages: "libsqlcipher-dev"` on shared-ci.yml |
| BOOTLEG | private | CI (CI+Deps+Justfile+Hooks) | — |
| chartright | private | Deps (CI + Justfile self-managed) | — |
| medical | private | Settings only (no managed files; Actions disabled) | — |
| financial | private | Settings only (no managed files; Actions disabled) | — |
| learning-journal | private | Settings only (no managed files; Actions disabled) | — |

## Project Structure

```
github/
  files-all.yaml       # renovate.json (seed only) + shared-auto-approve.yml + pull_request_template.md → 14 repos
                       # (all but github-config, medical, financial, learning-journal)
  files-ci.yaml        # shared-ci.yml → 11 repos (github-config, homelabconfigs, chartright, buzz-plugins self-manage CI)
  files-full.yaml      # shared-publish.yml → 3 PyPI repos
  files-hooks.yaml     # .hooks/pre-commit → 11 repos (github-config, homelabconfigs, chartright, buzz-plugins excluded)
  files-issues.yaml    # .github/ISSUE_TEMPLATE/ issue forms → 8 public repos (all but github-config)
  files-justfile.yaml  # Justfile → 10 repos (github-config, homelabconfigs, syncify, chartright, buzz-plugins excluded)
  files-release.yaml   # shared-release.yml + release-please-config.json → 6 release-tier repos
  repos-public.yaml    # RepositorySet: 9 public repos. Defaults = shared settings + public profile
                       # (auto-merge, rulesets, fork PR approval, secret scanning,
                       # release-app vars/secret);
                       # each entry sets visibility: public; the e2e ruleset is a per-entry YAML anchor
  repos-private.yaml   # RepositorySet: 9 private repos. Defaults = shared settings + private profile
  templates/           # ci-python.yml, Justfile, auto-approve.yml, publish.yml, pre-commit-hook,
                       # release.yml, release-please-config.json, renovate.json,
                       # pull_request_template.md, ISSUE_TEMPLATE/ (bug_report.yml,
                       # feature_request.yml, config.yml)
renovate-config/
  default.json         # Shared Renovate preset extended by all managed repos
.github/workflows/     # ci.yml, infra-plan.yml, infra-apply.yml, infra-drift.yml
```

## Key Patterns

**FileSet vs RepositorySet:** `files-*.yaml` distributes template files to repos (`via: push` = direct commit, no PR). `repos-public.yaml` and `repos-private.yaml` manage repo settings. Per-repo overrides use `vars:` (template variables) or `source:` (different file entirely).
**Public and private RepositorySets** — a repo's visibility is decided by which file its entry lives in. Each file's `defaults.spec` starts with an identical shared block (`archived`, `features`, `release_immutability`, `labels`) followed by its visibility profile (`merge_strategy`, `security`, `actions`, plus `visibility: private` in `repos-private.yaml` and `rulesets`, `variables`, `secrets` in `repos-public.yaml`). `repos-public.yaml` defaults carry the public-only settings (auto-merge, private vulnerability reporting, secret scanning and push protection, workflow write permissions, fork PR approval, the `main` ruleset, release-app variables/secret) but not `visibility`: every public entry sets `visibility: public` itself, so a private repo listed there by mistake fails to plan (gh-infra gets a 403 reading its rulesets) instead of being flipped public. `repos-private.yaml` sets `visibility: private` in its defaults, and its entries set `visibility` only as the first step of a private → public change (below). YAML anchors can't cross files, so a change to a shared setting, including the fields the two profiles' `merge_strategy`/`security`/`actions` blocks have in common, must be made in both files. An entry's `spec` merges over its file's defaults by key (a same-named ruleset replaces the whole ruleset). Consequences:
- **New public repo** — add the entry to `repos-public.yaml` with `visibility: public` in its `spec`. One apply creates the repo with the full public profile: settings, security (incl. secret scanning), Actions, the `main` ruleset, labels, variables, and the secret, and pushes the FileSets it is listed in as its first commits. Exception: a FileSet with an `executable: true` file (`files-hooks.yaml`) fails to plan for a repo that doesn't exist yet (`get HEAD: ... Could not resolve to a Repository`) and can't push one to an empty repo, so add the repo to `files-hooks.yaml` in a follow-up change, after the first apply.
- **Private → public** — two PRs, merged in order. A still-private repo in `repos-public.yaml` fails to plan: reading its rulesets gets a 403, and secret scanning isn't offered while it's private.
  1. Add `visibility: public` to the entry in `repos-private.yaml` and merge. The plan flips only `visibility`.
  2. Move the entry to `repos-public.yaml`, keeping `visibility: public`, and merge. The plan applies the public profile. Merge it right after step 1: until then the repo is public without the `main` ruleset, fork PR approval, or secret scanning.
- **Public → private** — move the entry to `repos-private.yaml` and drop its `visibility: public` line. One apply, no GitHub UI step: the desired spec no longer carries `fork_pr_approval`, so validation passes. The plan flips visibility, workflow permissions, and private vulnerability reporting, and leaves secret scanning unmanaged; gh-infra leaves unmanaged settings in place, so the `main` ruleset and `allow_auto_merge` stay on the repo, inert on GitHub Free. The release-app variables and the `RELEASE_APP_PRIVATE_KEY` secret also stay, and the secret is not inert: the repo's workflows can still use it to mint a release-app token that can write contents, pull requests and issues in every managed repo. Delete it (and the two variables) by hand: `gh secret delete RELEASE_APP_PRIVATE_KEY -R wpfleger96/<repo>`.
- **Move, never copy** — neither `validate` nor `plan` rejects a repo listed in both files. gh-infra diffs each entry separately, so the plan shows the full profile change for whichever entry doesn't match the repo, and every apply would flip the repo between the two profiles. The PR plan comment shows that change, so check it when moving an entry.

**Secrets** — secret values may only reference `${ENV_*}` variables; `apply` errors on non-prefixed refs and on unset/empty `ENV_*` vars (`plan` skips resolution). `infra-apply.yml` exports `ENV_RELEASE_APP_PRIVATE_KEY`. Every local `gh infra apply` needs it exported first — secret refs are resolved across ALL repos, even with `-r wpfleger96/<private repo>`. `plan` and `validate` don't need it.

**FileSet names** — every `files-<x>.yaml` sets `metadata.name: <x>`. Without a name, gh-infra identifies a FileSet by owner + sorted repo list, which `files-ci.yaml` and `files-hooks.yaml` would share. That identity labels the FileSet in plan output and names the default `via: pull_request` branch (`gh-infra/sync-<owner>-<name>`); `validate`, `plan`, and `apply` reject two `pull_request` FileSets that would share that branch on a repo.

**FileSet commit messages** — `commit_message` is a `<% %>` template with `.Repo` and `.Source.URL` (from `GH_INFRA_SOURCE_URL`, set in `infra-apply.yml` to the triggering commit). Every FileSet appends a `Source:` link; the blank separator line lives inside the `<% if .Source.URL %>` guard so local applies don't leave trailing blank lines. `.Vars` is not available in commit messages.

**Go template syntax — always use `index`, never direct field access:**
```
# ✅ Safe — returns "" for missing key (missingkey=error is active)
<%- if (index .Vars "shell") %>

# ❌ Panics at render time if the key is absent
<%- if .Vars.shell %>
```

**Managed-file header** — every distributed template must start with:
```yaml
# This file is managed by github-config. Do not edit manually.
```
Exception: `pull_request_template.md` has no header. `squash_merge_commit_message: PR_BODY` makes the PR body the squash commit body, so any header or comment would land in every commit on `main`.

**Self-managed CI** — repos with non-standard CI requirements (multi-component stacks, non-Python toolchains) own their `.github/workflows/ci.yml` directly. github-config only seeds `renovate.json` for these repos and keeps the other shared configs (`shared-auto-approve.yml`, the PR template) synced via `files-all.yaml`. Currently self-managed: github-config (Go-based gh-infra), homelabconfigs (Terraform + Ansible), chartright (pnpm/TypeScript monorepo), buzz-plugins (TypeScript Buzz plugins). **Public self-managed repos need a per-repo `rulesets` override in their `repos-public.yaml` entry** unless their CI emits the contexts the default ruleset requires (`checks`). github-config's CI emits `checks`, so it needs no override. buzz-plugins' future CI must emit `checks` too; until it has CI, PRs there need an admin bypass.

**E2E testing** — the `e2e` job in `ci-python.yml` is opt-in via `vars: e2e: "true"` in `files-ci.yaml`. Currently `ai-agent-rules`, `SNORE`, and `shell-configs` opt in. The default `main` ruleset requires only the `checks` context; each opted-in repo has a per-repo `rulesets` override in `repos-public.yaml` that additionally requires `e2e` (defined as `&main_e2e_ruleset` on `ai-agent-rules`; `SNORE` has its own copy of that ruleset that also requires `mobile`, the summary job of its `mobile.yml`, and that copy does not pick up later changes to the shared one). The managed `Justfile` keeps e2e out of the fast run (`test: uv run pytest -m "not e2e"`) and runs them separately (`test-e2e`; `test-all` runs everything). Repos without e2e-marked tests pass trivially (the recipe tolerates pytest exit code 5 = no tests collected). To add e2e tests to a repo: create `tests/e2e/`, mark tests with `@pytest.mark.e2e`, register the marker in pyproject, and use `-m 'not e2e'` (not `--ignore`) in `addopts`.

**Web frontends** — repos with a JS/TS frontend opt in via `web` (frontend directory) + `web_pm` (`npm` or `pnpm`) vars on shared-ci.yml in `files-ci.yaml`. This renders a `web` matrix leg that installs from the lockfile (`npm ci` / `pnpm install --frozen-lockfile`) and runs `just web-check` (type-check, lint and format checks, then the unit tests via `web-test`), Node setup pinned by `<web>/.node-version`, and a `pnpm/action-setup` step when `web_pm: "pnpm"`. The same vars on the Justfile FileSet render managed `web-*` recipes (SNORE). syncify self-manages its Justfile but conforms to the `web-*` recipe contract. Managed `web-*` recipes call package.json scripts, which must be named `type-check`, `lint-check`, `format-check`, `lint`, `format`, `build`, `test:unit`. `check-all` appends `web-install web-check` and `pre-commit` appends `web-install web-type-check web-lint web-format` for repos with the `web` var, so the managed pre-commit hook auto-fixes UI issues at commit time. `check` and `ci` still exclude web checks — the CI web leg runs them separately.

**Locked installs in CI** — `ci-python.yml` installs with `uv sync --locked` (and the frozen JS install above) directly rather than through the `sync` / `web-install` recipes, so a lockfile that is stale against its manifest fails CI instead of being silently re-resolved. The Justfile recipes keep re-locking for local use, and self-managed Justfiles (syncify) need no CI-specific recipes.

## Common Gotchas

1. **`ci-python.yml` excluded from actionlint** — `<% %>` directives are not valid YAML; CI explicitly skips it. Don't "fix" the syntax errors — they're intentional template directives.

2. **gh-infra is pinned via `.gh-infra-ref`** — all 4 CI workflows fetch that ref from `wpfleger96/gh-infra` and build from source; local builds must use the same ref. By default it pins an upstream release tag (push the tag to the fork first: `git fetch upstream --tags && git push origin <tag>`). While one of our upstream PRs awaits merge and release, pin a `dev` SHA instead: rebuild `dev` from `upstream/main`, merge in the PR branch, push, then set the SHA. Switch back to a release tag once the PR ships. Renovate doesn't bump this file, so moving to a new release is a manual one-line change.

3. **Private repos ignore `allow_auto_merge`** — GitHub Free plan silently accepts the API call but never applies it without rulesets. `allow_auto_merge` lives only in `repos-public.yaml` `defaults.spec.merge_strategy`; adding it to `repos-private.yaml` causes infinite plan drift.

4. **`via: push` needs the `workflow` OAuth scope** — `gh infra apply` uses `CreateCommitOnBranch` GraphQL to push to `.github/workflows/`. Confirm scope: `gh auth status`.

5. **Secrets can't be diffed** — `gh infra plan` shows new secrets but not existing values. Use `--force-secrets` after rotation.

6. **SC2129** — actionlint/shellcheck flags multiple `>> $GITHUB_OUTPUT` lines. Fix: `{ echo "k=v"; echo "k2=v2"; } >> "$GITHUB_OUTPUT"`.

7. **`release.yml` excluded from actionlint** — stale `@v3` metadata triggers actionlint#648; CI explicitly skips it.

8. **`fork_pr_approval` is public-only** — `gh infra validate` and `plan` both hard-reject it on private repos. It lives in `repos-public.yaml` `defaults.spec.actions` only; private repos have no equivalent setting. Set to `all_external_contributors` so every fork PR from an outside contributor needs maintainer approval before CI runs, not just first-timers.

9. **Secret scanning is public-only** — GitHub doesn't offer `secret_scanning` / `secret_scanning_push_protection` on user-owned private repos (only under Enterprise Managed Users), and plan rejects enabling them there, so they live only in `repos-public.yaml` `defaults.spec.security`; keep them out of `repos-private.yaml`. gh-infra reads both from the repo's `security_and_analysis`, which GitHub returns only to repo admins: when a non-admin token gets no value, plan errors on that repo and leaves it out. Push protection requires secret scanning.

10. **No `$comment` in `renovate.json`** — Renovate's config validator only whitelists `$schema` as an ignored key. Any other unrecognized field (including `$comment`) is rejected as an invalid config option. Use a YAML/JSON comment-less approach or put provenance in the managed-file header for non-JSON formats only.

11. **Plan output exposes private repo files** — `infra-drift.yml` (`plan --diff --detailed-exitcode`) and the PR plan comment from `infra-plan.yml` print managed-file diffs for every repo into public Actions logs/PR comments. The desired side is the public templates, but drifted content from private repos is printed verbatim. Don't put secrets in managed files.

12. **github-config's own workflows pin actions by full commit SHA** — `sha_pinning_required: true` on this repo makes GitHub reject any `uses:` with a tag or branch ref. Write `owner/action@<40-char SHA> # vX.Y.Z`; Renovate updates both. The infra-app token these workflows mint can administer every managed repo, so a retagged action must not be able to run here.

## Key Files by Task

| Task | File(s) |
|------|---------|
| Add repo to management | `github/repos-public.yaml` (entry sets `visibility: public`) or `github/repos-private.yaml` (inherits `visibility: private`) + relevant `files-*.yaml` |
| Distribute a new file | `github/templates/` + new or existing `files-*.yaml` (a new FileSet sets `metadata.name`) |
| Update CI template | `github/templates/ci-python.yml` |
| Update shared Justfile | `github/templates/Justfile` |
| Rename a synced file | Change its `path` in the FileSet and set `moved_from` to the old path: the apply deletes the old file in the same commit that creates the new one. Once the rename is applied everywhere, remove `moved_from`. Synced workflows are named `shared-*.yml`; keep the prefix, since the shared Renovate preset disables repo-level updates for `.github/workflows/shared-*.yml` so they are updated once, in `github/templates/`. Security-alert updates bypass that rule on purpose (Renovate forces them on); the next sync reverts them and the fix reaches every repo through the template update |
| Update Renovate preset | `renovate-config/default.json` (all repos); `files-all.yaml` only seeds `renovate.json` (`reconcile: create_only`), so each repo adds its own rules to its own `renovate.json` |
| Update PR/issue templates | `github/templates/pull_request_template.md` (via `files-all.yaml`), `github/templates/ISSUE_TEMPLATE/` (via `files-issues.yaml`; labels they apply live in `defaults.spec.labels` of both `repos-*.yaml` files) |
| Change branch protection | `github/repos-public.yaml` → `defaults.spec.rulesets` (per-repo: entry `spec.rulesets`) |
| Add repo secret/variable | per-repo `spec` in `github/repos-public.yaml` / `github/repos-private.yaml`, or `defaults.spec` for all repos in one visibility (secret values must be `${ENV_*}` refs) |
| Change infra workflows | `.github/workflows/infra-plan.yml` / `infra-apply.yml` / `infra-drift.yml` |
