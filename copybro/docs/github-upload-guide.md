# copybro — GitHub Upload Guide

27 Nov 2026 · Tania Chakraborty

Everything needed to put copybro on GitHub. The fastest way: create an empty private repo named `copybro`, unzip `copybro-github-repo.zip`, and drag its contents into GitHub's upload page. Takes about 10 minutes. Three ways are covered below; pick one.

## 1. What you have

| File | What it is | Where it goes |
| --- | --- | --- |
| `copybro-github-repo.zip` | The full repository: README, CHANGELOG, LICENSE, .gitignore, the docs folder and the skill folder | Unzip, then upload its contents to GitHub |
| `copybro-skill.zip` | Just the skill folder, zipped the way Claude expects it | Upload to Claude; also attach to a GitHub Release |

**Repository layout (after unzipping)**

```
copybro/                             <- repository root
├── README.md                        <- the repo's front page
├── CHANGELOG.md                     <- version history (1.0.0)
├── LICENSE                          <- copyright notice: © 2026 Tania Chakraborty
├── .gitignore                       <- keeps zips, OS files and secrets out
├── docs/
│   ├── research-foundation.md       <- the condensed research doc (start here)
│   └── github-upload-guide.md       <- this guide
└── copybro/                         <- the skill folder Claude loads
    ├── SKILL.md                     <- the skill's instructions
    └── references/                  <- 7 research files the skill reads for depth
        ├── 01-big-idea-insight-brief.md
        ├── 02-brand-strategy-science.md
        ├── 03-copywriting-craft.md
        ├── 04-campaign-casebook.md
        ├── 05-channel-format-craft.md
        ├── 06-ai-isms-and-evaluation.md
        └── 07-verification.md
```

14 files, about 355 KB in total. Every file is far under GitHub's limits.

**Heads-up on `.gitignore`**: on Mac and Windows, files starting with a dot are hidden by default. If you don't see it after unzipping: Mac Finder, press Cmd + Shift + . (full stop); Windows File Explorer, View → Show → Hidden items.

## 2. Repository settings (copy these in)

| Field | Value |
| --- | --- |
| Owner | Your organisation's GitHub account (recommended) or your personal account |
| Repository name | `copybro` |
| Description | Ad copywriting and big-idea skill for Claude. Interviews you, finds the insight, writes variants through classic copywriting principles, kills AI-isms, scores and picks the best. |
| Visibility | **Private** (recommended to start; it can be made public later) |
| Add a README | **Leave unticked** (the zip already has one) |
| Add .gitignore | **None** (the zip already has one) |
| Licence | **None** (the zip already has a LICENSE file with Tania Chakraborty's copyright; see section 7) |
| Default branch | `main` |

**Topics** (add from the gear icon next to "About" on the repo page): `claude`, `claude-skill`, `copywriting`, `advertising`, `ad-copy`, `marketing`, `big-idea`, `creative-strategy`, `ai-writing`, `prompt-engineering`

GitHub's rules for topics: lowercase letters, numbers and hyphens, 50 characters or less, and no more than 20 topics. Topic names are always public, even on a private repo.

## 3. Option A: upload in the browser (no installs, recommended)

1. Sign in to github.com. Top right, click **+** → **New repository**.
2. Fill in the fields from section 2. Leave README, .gitignore and licence empty. Click **Create repository**.
3. On the empty repo page, click the link **uploading an existing file**.
4. Unzip `copybro-github-repo.zip` on your computer. Open the unzipped `copybro` folder.
5. Select **everything inside it** (README.md, CHANGELOG.md, LICENSE, .gitignore, the `docs` folder and the inner `copybro` folder) and drag it into the browser. Don't drag the outer folder itself, or everything ends up one level too deep.
6. Check that GitHub lists `docs/...`, `copybro/SKILL.md` and `copybro/references/...` with their folders.
7. Commit message: `Add copybro v1.0.0`. Choose **Commit directly to the main branch**. Click **Commit changes**.
8. Check the repo page: README should show below the file list.

GitHub's browser limits: 25 MiB per file and up to 100 files at once. copybro is 14 files and about 355 KB, so it fits comfortably.

If `.gitignore` didn't upload (some browsers skip hidden files): on the repo page, click **Add file** → **Create new file**, name it `.gitignore`, paste the contents from section 9, commit.

## 4. Option B: GitHub Desktop (no command line)

1. Install GitHub Desktop from desktop.github.com and sign in.
2. **File** → **New repository**. Name: `copybro`. Local path: any folder. Leave README, .gitignore and licence empty. Click **Create repository**.
3. Open that new folder and copy the contents of the unzipped `copybro` folder into it (README.md, CHANGELOG.md, LICENSE, .gitignore, `docs`, and the inner `copybro` folder).
4. Back in GitHub Desktop, you'll see 14 changed files. Summary: `Add copybro v1.0.0`. Click **Commit to main**.
5. Click **Publish repository**. Tick **Keep this code private**. Choose the organisation if you're publishing to one. Click **Publish**.
6. Add the description and topics on github.com (section 2).

## 5. Option C: command line (git)

Create the empty repo on github.com first (section 3, steps 1 and 2). Then, in a terminal:

```bash
unzip copybro-github-repo.zip
cd copybro
git init -b main
git add .
git commit -m "Add copybro v1.0.0"
git remote add origin https://github.com/YOUR-ORG/copybro.git
git push -u origin main
```

Replace `YOUR-ORG` with your organisation or username. When asked for a password, use a personal access token or sign in through the browser prompt; GitHub no longer accepts account passwords for git.

With the GitHub CLI installed (`gh auth login` done), one command creates and pushes the repo:

```bash
gh repo create YOUR-ORG/copybro --private --source=. --push --description "Ad copywriting and big-idea skill for Claude."
gh repo edit YOUR-ORG/copybro --add-topic claude,claude-skill,copywriting,advertising,ad-copy,marketing,big-idea,creative-strategy,ai-writing,prompt-engineering
```

## 6. Publish a Release (so the team can download the skill zip)

1. On the repo page, right sidebar, click **Releases** → **Create a new release** (or **Draft a new release**).
2. **Choose a tag** → type `v1.0.0` → **Create new tag**. Target: `main`.
3. Release title: `copybro v1.0.0`.
4. Description: paste the 1.0.0 section of CHANGELOG.md.
5. Drag `copybro-skill.zip` into the **Attach binaries** box.
6. Click **Publish release**.

Anyone with access can now download `copybro-skill.zip` from the Releases page and upload it to Claude. The zip is attached to the Release, not committed, because `.gitignore` keeps zips out of the code.

## 7. Copyright and licence

copybro is © 2026 Tania Chakraborty, all rights reserved. The `LICENSE` file in the zip says so, and GitHub shows it on the repo page. Every file in the repo also ends with the copyright line. Don't pick a licence on GitHub's create page: that would add a second, conflicting LICENSE file.

The notice means nobody may copy, change or redistribute copybro without Tania Chakraborty's written permission, except people she has given access to.

The reference files summarise and attribute published books and articles, with short quotes only. The original works stay the property of their authors; keep it that way if the repo ever goes public, and don't add long passages from books.

## 8. Before you upload: checklist

- [ ] Unzipped folder shows README.md, CHANGELOG.md, LICENSE, .gitignore, `docs` and the inner `copybro` folder
- [ ] LICENSE reads "Copyright © 2026 Tania Chakraborty. All rights reserved."
- [ ] `copybro/SKILL.md` starts with the `name` and `description` lines between `---` markers
- [ ] Repo is set to **Private**
- [ ] README, .gitignore and licence were left empty on GitHub's create page
- [ ] No passwords, API keys, client data or `.env` files in the folder
- [ ] Commit message: `Add copybro v1.0.0`
- [ ] After upload: README shows on the repo page, description and topics added
- [ ] Release `v1.0.0` published with `copybro-skill.zip` attached
- [ ] Teammates who need it are added under **Settings** → **Collaborators and teams**

## 9. File contents for reference

**.gitignore** (paste this if the hidden file doesn't upload)

```
# OS files
.DS_Store
Thumbs.db
desktop.ini

# Editor folders
.vscode/
.idea/

# Build output (zips are attached to Releases, not committed)
*.zip
dist/

# Never commit secrets
.env
*.key
```

**Commit message**: `Add copybro v1.0.0`

**Release tag**: `v1.0.0` · **Release title**: `copybro v1.0.0`

## 10. Installing the skill in Claude from GitHub

1. Download `copybro-skill.zip` from the repo's Releases page. (Or zip the inner `copybro` folder yourself, so `copybro/SKILL.md` sits at the top of the zip.)
2. Upload the zip in Claude's skills settings. The exact steps live in Claude's help centre: support.claude.com.
3. Start a run with "run copybro" or paste an ad brief.

## 11. Updating copybro later

1. Edit `copybro/SKILL.md`, a reference file or a doc (on github.com, click the file → pencil icon; or edit locally and push).
2. Bump the version: add a section at the top of CHANGELOG.md (e.g. `## 1.1.0`), and say what changed.
3. Commit with a clear message, e.g. `Update AI-ism list for Q1 2027`.
4. Re-zip the inner `copybro` folder as `copybro-skill.zip`, publish a new Release (`v1.1.0`) with it attached, and re-upload it to Claude.

Version numbers: change the last digit for small fixes (1.0.1), the middle one for new rules or sections (1.1.0), the first one for a rework (2.0.0).

**Regular maintenance**: refresh the AI-ism lists every quarter; re-check platform character limits before live use; tune the score thresholds (70 / 80 / 72) on your own known winning and losing ads.

## 12. Troubleshooting

| Problem | Fix |
| --- | --- |
| Files landed inside an extra `copybro/copybro/copybro` level | You dragged the outer folder. Delete the repo files and re-upload the folder's contents instead |
| `.gitignore` missing | Hidden file was skipped; create it on github.com (section 9) |
| "Repository already exists" | Pick another name or use the existing repo |
| Push asks for a password and fails | Use a personal access token or `gh auth login`; account passwords don't work for git |
| Can't upload to the main branch | The branch is protected; commit to a new branch and open a pull request |
| Claude rejects the zip | Make sure the zip's top level is the `copybro` folder with `SKILL.md` inside it, not the repo root |

## Sources

- [GitHub Docs: Adding a file to a repository](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) (25 MiB per browser file, 100 files per upload)
- [GitHub Docs: Classifying your repository with topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) (topic rules)

---

Copyright © 2026 Tania Chakraborty. All rights reserved.
