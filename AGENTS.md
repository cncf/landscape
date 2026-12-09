# AGENTS.md

Trust these instructions and only search or re-read repository files if details here are incomplete or found to be in error.

## Overview

This is the data and logo repository for the [CNCF Cloud Native Landscape](https://landscape.cncf.io), built daily by [`cncf/landscape2`](https://github.com/cncf/landscape2).

- **Repository type:** Pure data/asset repository (YAML + SVGs). There is **no** application source code, `package.json`, `Makefile`, build step, or `npm test`.
- **Scale:** `landscape.yml` is ~1.17 MB (>21,000 lines) with 15 categories, 81 subcategories, and ~2,450 entries; `hosted_logos/` contains ~2,527 logo files (~66 MB). Do not load the entire `landscape.yml` into context—use `rg`/`grep` and line-range reads around the target subcategory.

## Repository Layout

- `landscape.yml` — Canonical dataset (schema-linked to `cncf/landscape2` `data.schema.json` on line 1).
- `hosted_logos/` — SVG logo files referenced by filename from `landscape.yml`.
- `README.md` — Inclusion rules, SVG logo guidelines, CNCF TAG values, and licensing.
- `docs/item_summary.md` — Reference for `extra.summary_*` item detail fields.
- `.github/workflows/validate.yml` — CI validation via `cncf/landscape2-validate-action@v2` (`target_kind: data`, `target_path: ./landscape.yml`) on `pull_request` and `merge_group`.
- `.github/workflows/preview.yml` — Posts an experimental `landscape.cncf.io` overlay preview link when a PR touching `landscape.yml` or `hosted_logos/*` is opened.
- `.github/PULL_REQUEST_TEMPLATE.md` & `.github/ISSUE_TEMPLATE.md` — Contributor checklist and PR-first policy.

## `landscape.yml` Structure & Conventions

Structure follows:

```yaml
landscape:
  - category:
    name: <Category Name>
    subcategories:
      - subcategory:
        name: <Subcategory Name>
        items:
          - item:
            name: <Project or Product Name>
            homepage_url: https://...
            logo: <filename.svg> # resolved from hosted_logos/
```

Key rules and fields:

- **Alphabetical ordering:** Keep items sorted alphabetically by `name` within each subcategory.
- **Required fields:** `name`, `homepage_url`, `logo` (filename only, no path prefix; file must exist in `hosted_logos/`).
- **Inclusion criteria:** Open-source projects need 300+ GitHub stars and a `repo_url` pointing to a single primary repository (not a GitHub org). Avoid adding commercial forks of OSS (Certified Kubernetes distributions are an exception) or duplicating entries across categories—use `second_path: ["Category / Subcategory"]` instead.
- **Organizations:** Set `crunchbase` to the owning organization (for CNCF projects, `https://www.crunchbase.com/organization/cloud-native-computing-foundation`), or `unnamed_organization: true` when no Crunchbase org applies.
- **Extra repos:** Use `additional_repos` (`- repo_url: ...`) for secondary repos. Set `allow_duplicate_repo: true` only when intentionally sharing a `repo_url` across entries.
- **CNCF projects:** Set `project` (`sandbox` | `incubating` | `graduated` | `archived`) and populate `extra` (`accepted: 'YYYY-MM-DD'`, `lfx_slug`, `clomonitor_name`, `dev_stats_url`, `artwork_url` when artwork exists in `cncf/artwork`, and `tag` if auto-detection in `landscape2-sites` is wrong).
- **Optional `extra` fields:** Community links (`blog_url`, `documentation_url`, `slack_url`, `youtube_url`, `linkedin_url`, `github_discussions_url`) and item summaries (`summary_personas`, `summary_tags`, `summary_use_case`, `summary_business_use_case`, `summary_release_rate`, `summary_integrations`, `summary_intro_url`). Avoid misspelled variants such as `summary_integration` or `documentation_ul`.
- **Logo requirements:** SVG format only in `hosted_logos/`. Must display the project/product name in English matching `name`, use a white or transparent background (not reversed), and prefer stacked over horizontal variants.

## Validation

Always validate changes before committing:

```sh
# Official schema & data check (matches CI in .github/workflows/validate.yml)
landscape2 validate data --data-file landscape.yml
```

If `landscape2` is not installed locally, verify YAML syntax, duplicate mapping keys, and `hosted_logos/` references with Ruby (available on macOS/Linux):

```sh
ruby -ryaml -rdate -e '
  data = YAML.safe_load(File.read("landscape.yml"), permitted_classes: [Date, Time])
  data["landscape"].each { |c| (c["subcategories"] || []).each { |s| (s["items"] || []).each { |i|
    abort("Missing logo: #{i["logo"]}") unless File.exist?(File.join("hosted_logos", i["logo"].to_s))
  }}}
  puts "OK"
'
```

## Attribution Requirements

AI agents must disclose what tool and model they are using in the `Assisted-by` commit footer:

```text
Assisted-by: [Model Name] via [Tool Name]
```

Example:

```text
Assisted-by: GLM 4.6 via Claude Code
```

## Pull Request Requirements

- Create changes on a dedicated branch; keep PRs focused on `landscape.yml` and `hosted_logos/` (or the specific files in scope).
- Sign off commits for DCO compliance (`git commit -s`) and include the `Assisted-by` trailer when applicable.
- Include a clear description referencing any related issues and complete the checklist in `.github/PULL_REQUEST_TEMPLATE.md`.
- Ensure the `Validate landscape.yml file` CI workflow passes and inspect the preview link posted on the PR.
