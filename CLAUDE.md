# CLAUDE.md

## Project overview

This is a **curated list of bioinformatics training materials** hosted on GitHub/GitLab. It is not a software project — it is a single-file collection (`README.md`) of links to free, open-source, markdown-based courses. Maintained by SIB Swiss Institute of Bioinformatics.

Licensed under **CC BY-SA 4.0** (see `LICENSE.md`).

## Repository structure

```
README.md            # The collection itself — all courses listed here
CONTRIBUTING.md      # Contribution guidelines and formatting rules
LICENSE.md           # CC BY-SA 4.0
.zenodo.json         # DOI metadata (creators, keywords)
.github/workflows/
  lychee-action.yml  # Link checker — fails on dead links
  toc-generator.yml  # Auto-generates table of contents in README.md
  count-courses.yml  # Counts courses with websites, updates badge via gist
```

There is no source code, no build system, no tests, no dependencies.

## Course entry format

Every entry in README.md must follow this exact format:

```md
- [**ORGANIZATION** COURSE TITLE](LINK TO REPO) | [website](LINK TO WEBSITE)
```

Example:

```md
- [**Carpentries** The Unix Shell](https://github.com/swcarpentry/shell-novice) | [website](https://swcarpentry.github.io/shell-novice/)
```

Rules:
- Start with `- ` (markdown list item)
- Organization name in bold (`**...**`)
- Repository link must be a GitHub or GitLab URL
- Website link is strongly encouraged but optional for some entries
- Add courses to existing topic sections when possible

## CI/CD workflows

All three workflows run on both `push` and `pull_request`:

1. **Link Checker** (`lychee-action.yml`): Validates every URL in the repo using lychee. Fails the build if any link is dead. This is the main quality gate.
2. **TOC Generator** (`toc-generator.yml`): Auto-updates the `## Contents` table of contents in README.md using doctoc. The TOC section between the `<!-- START doctoc -->` and `<!-- END doctoc -->` markers is auto-generated — do not edit it manually.
3. **Course Counter** (`count-courses.yml`): Counts entries that have `[website]` in README.md and updates a dynamic badge via a GitHub Gist.

## Common tasks

### Adding a course

1. Determine the correct topic section in README.md (e.g., Python, RNA-seq, Containers)
2. Add a new line following the entry format above
3. Ensure both the repo link and website link are valid and reachable
4. Do not edit the TOC section — CI will update it automatically

### Fixing a broken link

1. Identify the dead link (often reported via issues or the lychee CI check)
2. Find the correct updated URL or remove the entry if the resource no longer exists
3. Commit with a message like `fixes #<issue-number>` or `fixes broken link`

### Adding a new topic section

1. Add a new `### Topic Name` heading under the appropriate `## Category`
2. Add course entries under it
3. The TOC generator will automatically create the navigation entry

## Commit message conventions

This project uses short, direct commit messages:
- `fixes #42` — for issue-linked fixes
- `corrects typo` — for typos
- `adds missing title` — for content corrections
- `fixes broken link` — for dead link repairs

Keep messages concise and lowercase.

## Important conventions

- **Do not edit the TOC section** in README.md (lines between `<!-- START doctoc -->` and `<!-- END doctoc -->` comments) — it is auto-generated
- **All links must be valid** — the lychee link checker will fail CI on dead links
- **No code changes** — this repo is purely curated markdown content
- Contributions come as issues or PRs; see `CONTRIBUTING.md` for details
