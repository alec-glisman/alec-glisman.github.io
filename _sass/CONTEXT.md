# _sass/ — context for agents

## What to edit vs. leave alone

- **`_variables.scss`** and **`_custom.scss`** are the only files meant for hand-editing — colors, fonts, spacing overrides, and all custom component styles (`.research-card`, `.hero-intro`, etc.) live here (see root CLAUDE.md's Architecture section for the design-token summary).
- Everything else at this level (`_base.scss`, `_buttons.scss`, `_navigation.scss`, `_footer.scss`, `_page.scss`, `_archive.scss`, `_sidebar.scss`, `_syntax.scss`, `_forms.scss`, `_notices.scss`, `_tables.scss`, `_utilities.scss`, `_animations.scss`, `_mixins.scss`, `_reset.scss`, `_print.scss`) is Minimal Mistakes theme source — override via `_variables.scss`/`_custom.scss` instead of editing these in place, so theme upgrades from `upstream` don't conflict.
- **`vendor/`** (`breakpoint`, `susy`, `font-awesome`, `magnific-popup`) is third-party, fully off-limits.

Import order is fixed in `assets/css/main.scss` — `_custom.scss` is imported last, so overrides there always win the cascade.
