# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This repo contains a single deliverable: `portfolio_dashboard(linux).html` — a self-contained, static HTML guide written in Korean for migrating a Streamlit stock-portfolio dashboard from Windows to WSL2/Ubuntu.

Important: the Streamlit application the guide describes (`app.py`, `나의포트폴리오.xlsx`, `portfolio2.xlsx`, `run.sh`, etc.) is NOT in this repository. Those files live in the user's local project (`C:\Vibe coding\stock` on Windows / `~/stock` in WSL2). This repo holds only the documentation page — don't search here for the Python code the guide references.

## Working With It

There is no build system, package manager, test suite, or linter. The workflow is: edit the HTML file, then preview it by opening it in a browser.

The filename contains parentheses, so always quote it in shell commands: `"portfolio_dashboard(linux).html"`.

## Document Architecture

The page is fully self-contained: all CSS lives in the single inline `<style>` block in `<head>`. There is no JavaScript and no external resources (no CDNs, fonts, or images — icons are emoji).

Page structure: `.hero` header → `.toc` table of contents → seven `.section` blocks (`id="s1"` through `id="s7"`) inside `.container` → footer. When adding, removing, or reordering sections, keep three things in sync: the TOC anchor links, the section `id`s, and the `STEP N` badges (`.section-num`).

## Markup Conventions

Reuse the established class vocabulary rather than inventing new styles:

- Callout boxes: `.tip` (💡), `.warn` (⚠️), `.info` (ℹ️), `.success` (✅) — each starts with its emoji and a `<strong>` label
- Numbered instructions: `.step` containing `.step-num` and `.step-content`
- Code samples: `<pre>` blocks with manual syntax-highlight spans — `class="comment"` for `#` comments, `class="cmd"` for commands the reader runs, `class="prompt"` for literal file contents or shell prompts, `class="path"` for URLs and paths
- Side-by-side comparisons: `.compare-grid` with `.compare-card.win` / `.compare-card.linux`
- Card grids: `.lib-grid` / `.lib-card`
- Example AI prompts: `.prompt-label` followed by `.prompt-box`
- Inline: `<code>` for commands/paths/filenames, `<kbd>` for keystrokes

Visual language: dark theme (page background `#0f1117`, panels `#161b2e`) with a green Linux-themed accent (`#69f0ae`). Section headings are emoji-prefixed.

Language: all prose is Korean (`lang="ko"`). Write new content in Korean to match, keeping shell commands, code, and technical terms in English as the document does.
