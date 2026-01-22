# Translate content markdown to English

This ExecPlan is a living document. The sections `Progress`, `Surprises & Discoveries`, `Decision Log`, and `Outcomes & Retrospective` must be kept up to date as work proceeds.

PLANS.md is located at `/Users/exe-macbook/.codex/.agent/PLANS.md`. This document must be maintained in accordance with that file.

## Purpose / Big Picture

The goal is to make the entire `content/` tree readable to English-speaking readers while preserving the Hugo site structure, code samples, image references, and link targets. After this change, a reader can browse any page under `content/` and see English prose without broken formatting or altered code snippets.

## Progress

- [x] (2026-01-22 00:00Z) Located the ExecPlan requirements and created this plan.
- [x] (2026-01-22 00:20Z) Translate `content/_index.md` and `content/errata.md`, preserving front matter and markup.
- [x] (2026-01-22 00:32Z) Translate all section `_index.md` files under `content/` while preserving front matter keys.
- [x] (2026-01-22 04:25Z) Translate all topic markdown files under `content/` (excluding assets and code folders), preserving code blocks, images, tables, and links (completed: `content/slice/*`, `content/map/*`, `content/channel/*`, `content/compile/*`, `content/interface/*`, `content/stdlib/unsafe/*`, `content/stdlib/context/*`, `content/stdlib/reflect/*`, `content/sched/*`, `content/memgc/*`).
- [x] Scan for remaining Chinese text in markdown and fix any misses.
- [x] Summarize changes and provide verification notes.

## Surprises & Discoveries

None yet.

## Decision Log

- Decision: Keep existing `slug` values and other front matter keys unchanged while translating titles and body text.
  Rationale: Preserves existing URLs and internal references while still presenting English content.
  Date/Author: 2026-01-22 / Codex

## Outcomes & Retrospective

To be filled after translation is complete.

## Context and Orientation

The repository is a Hugo site with content in `content/`. Markdown files contain YAML front matter at the top (between `---` lines) and body content below. The site is structured by topic folders such as `content/channel/`, `content/map/`, `content/sched/`, `content/stdlib/`, and `content/memgc/`. Each topic folder has an `_index.md` file that introduces the section, and multiple question-specific markdown files. The `content/assets/` and other `assets/` folders contain images that are referenced from markdown; these files should not be modified. Code examples are enclosed in fenced code blocks and must remain unchanged. Link targets and image paths should be preserved exactly so Hugo can still resolve them.

## Plan of Work

First, translate the root landing page (`content/_index.md`) and the errata page (`content/errata.md`) to establish the English tone and confirm that links and tables render correctly. Next, translate all section `_index.md` files to keep navigation titles consistent. Then translate each question markdown file, preserving the original structure: headings, lists, blockquotes, tables, and all code blocks. Keep front matter keys as-is, but translate the `title` strings and any visible body text. When all files are updated, run a text scan over `content/**/*.md` to find any remaining Chinese characters and correct them. Finally, summarize edits and provide the verification approach.

## Concrete Steps

Work from the repository root: `/Users/exe-macbook/duong/go/src/github.com/OwnExcercise/go-questions`.

1. Edit `content/_index.md` and `content/errata.md` to English, preserving front matter and markup.
2. Edit all `_index.md` files under `content/` similarly.
3. Translate all remaining `.md` files under `content/` excluding `assets/` and `code/` directories.
4. Run a scan for remaining Chinese text:
   
   Example command (from repo root):
     rg -n "[\u4e00-\u9fff]" content

5. Fix any remaining untranslated text found by the scan.

## Validation and Acceptance

Acceptance is met when:

1. All markdown files under `content/` are in English, with code blocks, links, and image references unchanged.
2. A scan for Chinese characters in markdown returns no matches (or only within code samples that intentionally include Chinese string literals).
3. The site structure remains intact (front matter keys unchanged, files not moved).

## Idempotence and Recovery

Edits are safe to re-run. If a translation introduces a mistake, revert the specific file content and re-translate; no file moves or deletions occur. Keep backups by relying on git history if needed.

## Artifacts and Notes

None yet.

## Interfaces and Dependencies

No new dependencies are introduced. The work consists solely of textual edits to existing markdown files in `content/`.

Plan revision note: Created the initial ExecPlan for the translation task and documented the decision to preserve slugs while translating titles and body text.
