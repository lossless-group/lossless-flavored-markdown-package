---
title: "Maintain Media Blocks"
lede: "One plain block for a video, podcast or recording. Obsidian plays it today; this lets our websites play it too."
date_created: 2026-12-02
date_modified: 2026-12-02
date_authored_initial_draft: 2026-12-02
date_authored_current_draft: 2026-12-02
at_semantic_version: 0.0.0.1
status: Draft
publish: true
site_uuid: 459b0890-e6a0-4146-b9e6-b6ba230bfb55
hex_code: dib38f
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.5
tags:
  - Code-Fences
  - Media
  - Embeds
  - Stenographer
type: Specs
---

# Maintain Media Blocks

## Why

[Stenographer](https://github.com/lossless-group/stenographer) 0.3.0 writes a `media` block and plays it in Obsidian. LFM doesn't know the block, so a website shows it as code. This spec lets sites play it.

The block belongs to LFM, not to Stenographer. Sites must not depend on an Obsidian plugin.

## The block

````markdown
```media
url: https://youtu.be/NnTvZWp5Q7o
title: A talk worth quoting
by: Some Channel
start: 1:30
```
Source: [[A talk worth quoting]]
````

| Line | Needed? | Meaning |
|---|---|---|
| `url` | Yes | The video, podcast or recording. A bare link on its own line also counts |
| `type` | No | `audio` or `video` |
| `title`, `by` | No | Caption text |
| `transcript` | No | Written by Stenographer 0.3.0 only. Still read |
| `start` | No | `90`, `1:30`, `1:02:03` or `1m30s` |

## Rules

1. **The link wins.** `type` is used only for a direct link that doesn't end in a known file name. It never changes a YouTube video into something else.
2. **No line names the site.** The link already says it, and two answers can disagree. The `Source` line below the block is ordinary text with a wikilink, so Obsidian tracks it. See `One-Canonical-File-Per-Source` in content-farm's issues.
3. **`type` has two values.** Podcast, talk and interview describe content, not the player. They belong in the transcript's frontmatter.
4. **Unknown lines are ignored.** An unknown `type` counts as none.
5. **Only `http` and `https` links play.**
6. **LFM reads; the site draws.** LFM ships no player.
7. **A block LFM can't use stays a code block.**

## Who does what

| Who | Job |
|---|---|
| Stenographer | Writes the block, draws it in Obsidian |
| LFM | Reads the block, says which player fits |
| The site | Draws the player in its own style |

## In LFM

An opt-in format at `@lossless-group/lfm/formats/media`, following `yang` and `plantuml`:

- `match: ['media', 'stenographer']`. The second name is Stenographer's first one, and still works in Obsidian.
- `parse` returns `{ url, type, title, by, transcript, start, player }`.
- `player` comes from `classifyLink` where it can. That covers YouTube and Vimeo today. Spotify and SoundCloud are planned in the provider catalog, and Apple Podcasts needs adding.
- `transcript` stays a wikilink. The site resolves it with its own wikilink resolver.

## Privacy

- **Show the Transcript link only when that note is published.** Otherwise don't write its name into the page at all. Meeting transcripts are always `publish: false`.
- Consider loading a player only after a click, so a page visit doesn't contact YouTube or Spotify.

## Order

1. The format and its tests, sharing cases with Stenographer's `tests/embed.test.ts`.
2. One player in the shared Astro package, tried on `fullstack-vc`.
3. Other sites as they need it.
4. The same player for `:::transcript` times. See [Maintain Transcript Blocks and Dialog Embeds](Maintain-Transcript-Blocks-and-Dialog-Embeds.md).

## Open questions

- Does `fullstack-vc` want click-to-load?
- Recordings inside the vault, such as `[[call.m4a]]`: which sites would ever publish one?
