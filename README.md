# HIGHGUINet.github.io

Guisik Kim's personal homepage. Built with Jekyll + GitHub Actions - pushing to `main`
automatically builds and deploys to `https://highguinet.github.io`.

## Adding a publication or award (auto-deployed)

1. Put the PDF (or image) file in `paper/<year>/`.
2. Add an entry to the relevant file: `_data/publications.yml` (`type: journal` or
   `conference`; journal entries use a `journal:` key such as `tip` to reference
   `_data/journals.yml` for shared metrics), `_data/awards.yml` (awards), `_data/patents.yml` (patents), or
   `_data/news.yml` (news).
3. `git add -A`, `git commit`, `git push` - GitHub Actions builds and deploys
   automatically (takes 1-2 minutes).

Journal metrics are maintained in `_data/journals.yml`. Record the JIF reference year
and official source URL when updating an Impact Factor. Set `quartile: Q1` only when
the JCR rank is verified, with its year, category or publisher ranking basis, and source.
Other quartiles are not displayed. IF values of 10 or higher are highlighted automatically.

MTAP papers use a per-paper `metrics_at_publication` block in
`_data/publications.yml`. This is the latest JIF already released on the paper's
online publication date, not the JIF calculated for the publication year. Keep
the online date, JIF reference year, JCR release date, and evidence URLs together.
The rendered badge explicitly says `at publication`.

## Continuing on a company PC or another Codex account

The project is stored in GitHub, independently of the Codex account. Keep the
existing repository; its owner does not need to change. A new clone includes
the website, figures, history, deployment workflow, and these maintenance notes.

1. Install Git and GitHub CLI on the company PC, then reopen PowerShell.
2. Authenticate GitHub as `HIGHGUINet` (or an account granted write access to this
   repository) and configure Git authentication:
   ```powershell
   gh auth login
   gh auth setup-git
   ```
3. In the parent folder where the project should live, clone it:
   ```powershell
   git clone https://github.com/HIGHGUINet/HIGHGUINet.github.io.git
   cd HIGHGUINet.github.io
   ```
4. Sign into Codex with the company account and open that cloned folder as a
   local project. Start a chat with: "Read AGENTS.md and README.md, then continue
   maintaining this homepage." Repository instructions preserve the project
   conventions independently of the previous chat.
5. Set the Git author name and email locally if Git requests them. Make the
   requested edits, review the diff, commit the relevant files, and push to main.
   The existing GitHub Actions workflow deploys the site automatically. Ruby is
   needed only for an optional local preview, not for GitHub deployment.

Before working from another PC, use `git pull --ff-only` on a clean main branch.
Commit and push completed changes before switching PCs.

Ignored subscription/unpublished PDFs and the original ZIP are not included in
a clone. Copy needed local-only papers separately if figure extraction is
required; preserve their exclusions from the public repository. Sign in afresh
on the new PC rather than copying authentication files.

## Local preview (optional, requires Ruby)

```
bundle install
bundle exec jekyll serve
```

## TODO

- Once the ICIP 2026 Grand Challenge paper (`ICIP_2026_Grand_Challenge_Paper_GUISIK_KIM_camera_ready.pdf`)
  is officially published, add the `pdf` field in `_data/publications.yml` and remove it from
  `.gitignore` (title/authors are already filled in)
- Once the ACCV 2026 paper (`418_Interference_Gated_Continu.pdf`, "Interference-Gated Continual
  Learning for Deepfake Detection") is officially published: add the `pdf` field in
  `_data/publications.yml` and remove it from `.gitignore` (the author list has been supplied)
- Swap the profile photo (`figures/me.png`) for a different one if desired
- Fill in patent numbers in `_data/patents.yml` (US/EP/JP, and the missing KOR ones)

## PDF publishing policy

The following PDFs are kept out of the public repo (listed in `.gitignore`; the local copy
stays in `paper/`):
- Papers in subscription journals (IEEE TIP, T-ITS, GRSL, MTAP, IET Computer Vision, etc.)
- Papers not yet officially published (ICIP 2026 Grand Challenge, ACCV 2026)

Open-access journals (IEEE Access, Sensors/MDPI, etc.) and already-published
conference/workshop papers have their PDFs published as usual.

A cropped teaser figure (`image:` field) is fine to publish even when the `pdf` field is
withheld - it's a small preview, not full paper distribution.
