# Xusix Theme for Mastodon

A red, dark-chrome theme for Mastodon **5.0** (vanilla upstream only).
It overrides Mastodon 5.0's design tokens with the Xusix red brand ramp
(see `app/javascript/styles/xusix/variables.scss`), keeps the raised
dark chrome for buttons and the page background, and keeps the old
horizontal, image-faded link cards.

It is not a glitch-soc flavour/skin — that is a separate, later piece of
work. It also does not try to restyle the 5.0 navigation panel or column
header: those are CSS Modules in 5.0, so they follow the theme's base
tokens (`--color-bg-desktop` / `--color-bg-primary`) instead of having
their own gradient chrome. See the notes in
`app/javascript/styles/xusix.scss` and `app/javascript/styles/xusix/diff.scss`.

## Install (non-Docker)

Copy the files from `app/javascript/styles/` into the same path in your
Mastodon 5.0 installation, copy `app/javascript/images/` the same way,
and merge `config/themes.yml` from this repo into your installation's
`config/themes.yml` (it adds the `xusix` entry; the `default` entry is
upstream Mastodon 5.0's). Then rebuild assets as usual and select
“xusix” in Preferences → Appearance → Theme.

The theme declares no accent colours in `themes.yml`, so Mastodon does
not offer an accent picker for it — red is baked in.

## Install (Docker)

Use the `Dockerfile` in this repo to build a new image from a published
official Mastodon image:

```sh
./build.sh
```

The Dockerfile pins Mastodon to **v5.0.0** (`ARG MASTODON_VERSION`,
overridable with `--build-arg MASTODON_VERSION=v5.0.1` for a 5.0.x patch
release). Do not unpin it: an unpinned fetch is how an instance
accidentally jumped to Mastodon 5.0 in the first place. A major-version
bump needs a theme audit first.

## Files

- `app/javascript/styles/xusix.scss` — token overrides (dark, light,
  high-contrast), via Mastodon 5.0's `--base-color-*` system.
- `app/javascript/styles/xusix/variables.scss` — the Xusix / Cubik
  colour ramp (oklch).
- `app/javascript/styles/xusix/diff.scss` — scheme-invariant dark chrome
  (buttons, page background, tab bar).
- `app/javascript/styles/xusix/redesign.scss` — horizontal link cards,
  faded card images, no red-on-hover.
- `config/themes.yml` — theme entries for Mastodon 5.0's themes system.
