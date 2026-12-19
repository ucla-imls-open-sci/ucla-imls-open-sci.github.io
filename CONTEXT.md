# UCLA IMLS Open Science: Project Context

Last updated: 2026-12-18. For build commands and conventions, see `AGENTS.md`. For editors, see `GUIDE.md`.

## Overview

This repository is the UCLA IMLS Open Science for Librarians curriculum hub (https://ucla-imls-open-sci.info/). It catalogs open lessons that teach librarians technical skills and open science principles. The site's main job is now pilot recruitment and pilot credit: instructors teach a lesson at their own institution and report back.

## Stack

- Astro v5, static output, deployed to GitHub Pages by GitHub Actions (`.github/workflows/deploy.yml`).
- Keystatic CMS at `/keystatic` in dev. SCSS with a Bootstrap 4 "Agency" theme.
- Content collections in `src/content/` (schemas in `src/content/config.ts`):
  - `lessons/`: one YAML file per lesson (metadata, authors, status, pilots).
  - `blog/`: Markdown and Markdoc posts.
- Global data in `src/data/`: `sitetext.yml` (authors, staff), `navigation.yml`, `style.yml`, `github-health.json`.
- Lesson pages are generated from `src/pages/lessons/[slug].astro`.

## Lesson status and pilots

Status values: `pre-alpha`, `alpha`, `beta`, `mature`. Author self-pilots move a lesson to beta. External pilots, where someone who did not write the lesson teaches it and reports back, move it toward mature.

Each lesson has a `pilots` list. Each pilot can carry a structured `instructors` list with `name`, `orcid`, `github`, and `role` (`instructor` or `helper`). The lesson page and the JSON-LD use this list to credit pilot instructors with links. The schema has no affiliation field, so affiliations go in the pilot's `note`.

## Pilot funnel

- Pilots start from a GitHub issue template (`.github/ISSUE_TEMPLATE/pilot-interest.yml`). There are no web forms. Reports use `pilot-report.yml`.
- `src/pages/pilot.astro` is the landing page. `PilotBanner.astro` and `LessonStatusBanner.astro` point to it.
- `.github/workflows/add-pilots-to-project.yml` adds new pilot issues to the project board.
- After a pilot signs up, we open a coordination issue in the lesson's own repo and connect the pilot with the lesson authors. Pilot outcomes are recorded in the lesson YAML.

## Citations

- Each lesson has a `CITATION.cff` in `generated_citations/`, built by `scripts/generate_lesson_cffs.py`.
- `scripts/create_prs.sh` opens PRs in the lesson repos. It needs an authenticated `gh`.
- CFF 1.2.0 person objects have no `contributors` or `role` field.
- Check lesson-author ORCIDs against the public ORCID API before you publish them.

## Accessibility

A WCAG 2.1 AA audit was done in March 2026. Keep these in place:

- Skip link in `Layout.astro`, and one `<h1>` in `Masthead.astro`.
- Contrast-checked colors for stat numbers, pilot buttons, legend text, and success badges.
- `aria-hidden="true"` on decorative icons, `prefers-reduced-motion` rules on animated components, and screen-reader notices on `target="_blank"` links.
- `width` and `height` on every `<img>`.
- Dark mode (`src/styles/_sass/base/_dark-mode.scss`): the toggle label sits on the `<input>`. Check table and card text in both modes.

## Working rules

- This is a shared repo. Use a branch and a PR. Do not push to `main`.
- Outreach drafts (emails, Slack posts, blog drafts, screenshot scripts) do not belong here. Keep them outside the repo.
- Local session notes such as `HANDOFF.md` stay untracked.

## Links

- Live site: https://ucla-imls-open-sci.info/
- Pilot-interest issues: https://github.com/ucla-imls-open-sci/ucla-imls-open-sci.github.io/issues?q=label%3Apilot
- Carpentries blog post: https://carpentries.org/blog/2026/02/imls-open-science-lessons/
