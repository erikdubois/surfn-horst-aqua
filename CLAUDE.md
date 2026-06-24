# CLAUDE.md — surfn-horst-aqua

## Project overview

Standalone repo for the **Surfn-Horst-Aqua** folder-icon theme — the places-only folder set extracted
from Mint-Y, re-based onto the Surfn fallback. Part of the Horst collection.

## Current state

Ships one theme: `usr/share/icons/Surfn-Horst-Aqua/` — folders only. Packaged as `surfn-horst-aqua-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/surfn-horst-aqua/`), `depends=('surfn-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits Surfn. `icon-theme.cache` gitignored
  (rebuilt by the pacman hook on install). Theme/repo casing follows the family convention.
