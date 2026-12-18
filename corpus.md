# Corpus

A proposed default layout and set of rules for `corpus/`, the reference library in a Caldera. Change it to suit your own work.

The corpus holds what you and your agents look things up in: saved standards, documentation, code, data, articles, and your own research. Keep it in its own Git repository with no remote. `private` will hold other people's copyrighted work, so the repository should never be published.

## Public and private

The first split is by license, not by price or by how you got the material.

| Folder | What goes in it |
| --- | --- |
| `public` | Public domain or openly licensed, and free for anyone to download. It can be used, changed, and shared, including commercially, as long as each item's license is followed |
| `private` | Everything else: your own work, anything paid, and anything copyrighted without an open license. For study and reference only |

- **`public` goes by license, not by price.** An item belongs there only if it's public domain, or its license allows both commercial use and changed copies. Record that license in its index row.
- **When unsure, use `private`.** That covers no stated license, a license that bars commercial use or changes, and terms that forbid collecting the content.
- **A collection with mixed terms goes in `private`,** unless the restricted part is easy to leave out.
- **Nothing in `public` may link to or mention `private`.** The other way around is fine.

A useful test: could you publish the item in a repository of its own, changed or unchanged, while following its license? If not, it's private.

This sorts material by the license it states. It isn't legal advice, and an open license still has terms to follow, such as giving credit.

## Folders

The second split is by main use. A dash means the default has no such folder.

| Folder | In `public` | In `private` |
| --- | --- | --- |
| `archive` | - | Retired material kept for reference only, including the working files behind your own reports |
| `articles` | Blog posts and articles under an open license | Other people's posts and articles with no open license for their text |
| `assets` | Fonts, icons, images, and other media to use directly | Media with restricted terms, and notes on where to find more |
| `code` | Software projects kept for their code, mostly cloned open-source repositories | Your own projects, and others collected without an open license |
| `datasets` | Structured data under an open license | Structured data you made, or that has restricted terms |
| `design-inspiration` | - | Links, screenshots, and sites to study rather than reuse |
| `documentation` | Standards, manuals, and reference sites, even when they come as a Git repository | Standards and manuals that are paid for or have no open license |
| `research` | Published papers by others | Your own analysis and AI-generated reports |
| `skills` | Agent skills: repositories whose main content is `SKILL.md` folders | Your own agent skills, and others with no open license |
| `video-transcripts` | - | Transcripts and catalogs of other people's videos |

## Filing

- **Existing folders first.** File each item in a folder that already exists when one fits. When none does, propose a new folder and say why, instead of forcing the item into a poor fit.
- **No empty folders.** Don't make a folder for something you might collect one day. Make it when its first item arrives, and remove it when its last one leaves. The table above already records what it would be called. The user may keep an empty folder for a reason, so an agent asks before removing one it didn't empty.
- **Keep a collection together.** Choose `public` or `private`, then the folder by main use, and don't spread one collection across folders.
- **Collect when a task needs it.** Keep a list of candidates instead of collecting ahead of time.
- **Saved copies don't change.** Never edit one. Add a newer capture next to it instead. Index files and your own notes can change.
- **Reports are leads, not facts.** Check a claim in your own or an AI-generated report against its original source before relying on it.
- **Private code is skipped by default.** Leave `private/code` out of searches and comparisons unless the user points to something in it.

## Index files

Each folder has an `index.md` with one row for each item:

- What it is, and why it's here
- Its source, version or commit, and capture date
- Known gaps
- Its license, for anything in `public`
- Whether Git tracks it

## What Git tracks

Track anything you couldn't get back as the same exact copy.

| Kind | Git |
| --- | --- |
| Your own research, analysis, scripts, and processed data | Track |
| Web pages and transcripts that could change or disappear | Track |
| Public repositories that can be cloned again at the same commit | Ignore, and record the source and commit |
| Anything with a backed-up original elsewhere | Ignore. Keep a copy only as a frozen snapshot for study, and record its date |
| Bulk data | Ignore, and track its manifest and scripts |

- **Cloned repositories:** use `git clone --depth 1` and keep the `.git` folder, which records the source and commit. Add the folder to `.gitignore`, and to `.ignore` as an exception so that search tools still find it.
- **Before committing a tracked collection:** remove secrets, `node_modules`, build output, and embedded `.git` folders.
- **Staging:** use plain `git add`, never `-f`, which overrides the ignore rules.
