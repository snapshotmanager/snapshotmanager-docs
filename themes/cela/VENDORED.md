# Vendored Cela theme

This directory is a **vendored copy** of the Cela theme, not a git submodule.
It carries local patches, so it must not be replaced wholesale by an upstream
checkout.

- Upstream: <https://github.com/edwardzcn-decade/cela>
- Vendored from commit: `a05269464eaa70ef742520d35ce4f901c55aac2f` (2026-05-09)
- Upstream `min_version`: 0.22.1

## Why this is vendored rather than a submodule

Upstream Cela targets Zola 0.22.x and has not been updated since 2026-05-09.
Zola 0.23 replaced Tera 1 with Tera 2, a template-engine rewrite that upstream
Cela does not build against. The theme therefore needs local patches, which a
plain submodule pin cannot carry.

A previous attempt to track this as a submodule left the repository in a broken
state: `.gitmodules` named `themes/cela`, but no gitlink was ever committed, so
the files stayed tracked as ordinary blobs. A later checkout of the parent
repository overwrote part of the submodule working tree with much older
versions, leaving a directory that mixed two theme revisions. `.gitmodules` has
been removed to prevent that from recurring.

## Local patches

All of them adapt the theme to Zola 0.23 / Tera 2, except where noted.

| Change | Files |
| --- | --- |
| `{% macro %}` / `{% import %}` → `{% component %}` and `{{ <name arg="x"/> }}` calls. Tera 2 removed macros; components are global, so no import is needed. | `macros/extra_icon.svg.html`, `macros/social_icon.svg.html`, plus 8 call sites |
| Tests take named arguments: `is starting_with("x")` → `is starting_with(pat="x")` | 13 sites |
| `trim_start_matches` / `trim_end_matches` → `trim_start` / `trim_end`. Tera 2's versions take `pat=` and strip a repeated exact prefix/suffix, matching the old semantics. | 13 sites |
| `concat` filter was deleted with no replacement; the meta line is now built by string concatenation. Also skips the author when unset, which previously left a dangling `·` separator. | `partials/post/post_meta.html` |
| Tera 2 treats undefined variables as hard errors rather than as falsy, so `page` / `section` / `term` / `taxonomy` are defaulted to empty maps. | `partials/head.html` |
| **Not a Tera 2 fix:** added a `config.extra.cela.header_logo` hook so a site can supply its own header image without overriding the whole header template. Upstreamable. | `partials/common/site_header.html` |

Tera 2 also errors on undefined *nested* config fields, which is why
`config.toml` must define `[extra.cela.nav_card]` even when it is disabled.

## Re-syncing with upstream

A clone of upstream is kept at `.git/modules/themes/cela` from the previous
submodule attempt. To see what has changed upstream:

```sh
git --git-dir=.git/modules/themes/cela fetch origin
git --git-dir=.git/modules/themes/cela log --oneline a052694..origin/main
```

Re-apply the patches above after taking any upstream changes, then run
`zola build` and work through `themes/cela/docs/smoke-checklist.md`.
