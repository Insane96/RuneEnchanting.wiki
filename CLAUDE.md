# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the GitHub wiki for **RuneEnchanting**, a Minecraft mod. The repository contains only Markdown documentation files — there is no source code, build system, or tests.

## Repository Structure

- `Home.md` — wiki landing page, only points to the sidebar
- `_Sidebar.md` — navigation, one section per Minecraft version
- `[version]-*.md` — version-specific pages: `[1.21.1]-Data-Pack.md` (sockets, Part Breaker loot tables, advancement triggers), `[1.21.1]-Tags.md`, `[1.21.1]-Game-Rules.md`, `[1.21.1]-Commands.md`

The wiki is for pack makers and server owners. It intentionally doesn't list the runes, the config options, the loot modifiers or the recipes.

## Authoring Conventions

- Page filenames use the format `[MC-version]-Topic-Name.md` with hyphens replacing spaces.
- Internal wiki links use the GitHub wiki syntax: `[[display text|Page-Name]]`
- JSON examples are wrapped in fenced code blocks with the `json` language tag.
- Link default data to the mod's repository on the `1.21.1` branch (`https://github.com/Insane96/RuneEnchanting/tree/1.21.1/...`).
- Don't mention config option names: describe them in gameplay terms ("changeable in the config").

This documentation refers to the `..\RuneEnchanting` project.

## Maintenance
Periodically check `..\RuneEnchanting\changelog.md` and the source under `..\RuneEnchanting\src\main\java` (plus the data in `src\main\resources` and `src\generated\resources`) against these pages, and update whatever has drifted (new/removed tags, socket defaults, Part Breaker loot tables, triggers, commands, game rules) — don't wait for the user to point out every gap.
