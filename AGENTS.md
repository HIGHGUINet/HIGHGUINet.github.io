# Homepage maintenance

This Jekyll repository serves https://highguinet.github.io/ from
HIGHGUINet/HIGHGUINet.github.io. A push to main triggers the build and deployment
in .github/workflows/deploy.yml. Keep this repository and URL when changing PCs
or Codex accounts. See README.md for new-PC setup.

## Content and layout

- All public website text is English. Use ordinary hyphens instead of em dashes.
- index.md holds the introduction, collaboration section, selected publications,
  and reviewer activity. Structured content lives in _data/*.yml.
- Publications show conferences before journals. Keep ACCV 2026 first among the
  2026 conference entries. Preserve the user's selected-publication order:
  ICIP 2026 Grand Challenge, ECCV 2026, CVPR 2026 NTIRE.
- News dates use years only. Do not reintroduce ICTC papers or the removed
  "as corresponding author" award labels.
- Use representative overview, architecture, flowchart, or observation figures
  from the matching paper. Existing figure mappings are intentional. Keep figures
  on the left with readable text alongside them and check the mobile layout.

## Journal metrics and PDFs

- Current journal metrics and sources are in _data/journals.yml. Show verified
  JCR Q1 only; do not substitute CiteScore or SJR quartiles. IF >= 10 is highlighted.
- MTAP uses metrics_at_publication in _data/publications.yml: the latest JIF
  already released on the paper's online publication date, with its reference
  year. Compare actual JCR release dates. Do not use the publication year's JIF
  if it was released later. Keep evidence URLs in the data; do not add a public
  "Metrics & sources" control.
- Subscription-journal and unpublished PDFs are intentionally ignored locally.
  Do not add their PDFs or PDF links to the public repository. Check .gitignore
  and README.md before publishing a paper. Figure previews can be included.

## Verification and deployment

- Inspect git status and keep changes scoped to the request.
- When available, build with bundle exec jekyll build. For content updates,
  verify the changed rendered cards and links; avoid implementation-mirroring tests.
- For a requested live update, commit and push the relevant files, follow the
  GitHub Actions run for that exact commit, and verify the live page.
- README.md and AGENTS.md are excluded from the generated website.
