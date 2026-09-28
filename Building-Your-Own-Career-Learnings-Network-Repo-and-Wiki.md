_[Learning Hub](https://second-hand-tigers.github.io/) › [Career Learnings Directory](https://second-hand-tigers.github.io/career-learnings-directory/)_

# Building Your Own Career-Learnings Network

This page is for two audiences at once: second-hand-tigers contributors setting up their own `<username>-career-learnings` repo, and anyone outside the org who wants to replicate this pattern for their own organization or site. Both get the same answer, because the pattern isn't org-specific.

If you're a contributor working with an AI assistant (Claude or otherwise) to draft your wiki pages, the short version is at the bottom: **give it your outline, your repo name, and a link to this page.** Everything above that is the "why" and the conventions the assistant needs to follow.

## The Overall Shape

The structure is three layers, not a flat list of repos:

```
org hub  →  career-learnings-directory  →  <username>-career-learnings (yours)
```

The **org hub** is a single switchboard — it lists Topic Areas and Career Learnings as parallel sibling categories and links down into each. The **directory repo** lists every contributor and links down into their individual repos. Each **contributor repo** is self-contained: its own README, Wiki, Project board, and `/slides` folder.

Deliberately **not** part of this shape: sideways links between contributor repos, or between a contributor repo and unrelated topic-area repos. As more repos get added on both sides, direct sibling-to-sibling links create an N-to-1 (soon N-to-M) maintenance burden with no natural stopping point — every repo would need to know about every other repo, and the list keeps changing. Instead, every page carries a **breadcrumb trail** back up the hierarchy (`Learning Hub › Career Learnings Directory › <Your> Career Learnings`). The trail only ever points upward, so it never needs updating as new sibling repos are added. That's ordinary navigation hygiene, not a maintenance burden, and it's why you'll see it at the top of every page in this network, including this one.

## Naming Convention

`<github-username>-career-learnings` — anchored to your actual GitHub username, not your full name, so the pattern stays self-documenting for whoever comes after you. Settle on your naming convention before you build anything: URLs end up baked into wiki page footers, README links, and the directory's contributor table, and a rename later is expensive precisely because it touches all of those places at once.

## Repo Layout

Four parts, all inside your own repo:

1. **README.md and a matching GitHub Pages `index.md`.** The README is the repo view; `index.md` is the reader-facing site. Both lead with a **Where to Start** table (bottom line up front: the content comes first), then Other Topics, why this exists, how the repo is organized, and About Me. The README carries a "Toggle to Page View" link; `index.md` deliberately has no link back to the repo view, so readers stay on the site. Links in `index.md` use Pages URLs (`https://<org>.github.io/<repo>/`); wiki links stay on github.com, since wikis aren't served by Pages.
2. **Wiki, with a Home page that mirrors the README's topic tables** (Where to Start, Other Topics, About the Author), plus a **Job Aids** table that starts empty. Fill it in as reusable checklists, templates, or worksheets emerge; don't force it before something is actually reusable.
3. **Project board** — start from a blank **Board**, not one of GitHub's curated templates (Team backlog, Iterative development, etc.) — those carry Sprint/Estimate/iteration fields built for team workflows that just add overhead for a single-person content backlog. Three columns work well: **Not Started → Drafted → Posted**, more precise than generic To Do/In Progress/Done for tracking a wiki page's actual lifecycle. One caveat: GitHub's built-in "closing an issue moves it to Done" workflow targets a status column literally named **Done**. If you rename that column (e.g. to "Posted"), either keep a column named exactly "Done" too, or repoint the workflow yourself (Project menu → Workflows → "Item closed") — otherwise a closed issue can spawn a stray new "Done" column instead of landing where you renamed it.
4. **`/slides`** — original source material (decks, docs), organized by topic, that your wiki pages draw from.

## Structure vs. Content

This is the distinction that matters most if you're starting from an existing contributor's repo as a reference: **copy the scaffolding, not the topics.** The four-part layout above, the naming convention, the style conventions below — all of that is meant to be reused directly. The actual topic list is not. Two contributors, or two organizations running this pattern, should end up with visibly different topic lists, because your career and theirs aren't the same career. If they don't end up different, something got copied that shouldn't have been.

In practice this means: when you (or an assistant helping you) look at an existing repo like `badocter-career-learnings`, treat its page structure, its cross-linking style, and its Related-footer pattern as the template — not its subject matter. Your outline replaces the topic list entirely; the conventions below are what stay constant.

## Style Conventions

- **Breadcrumb trail at the top of every page.** Use the full trail, with Pages URLs for the levels above the wiki: `_[Learning Hub](https://second-hand-tigers.github.io/) › [Career Learnings Directory](https://second-hand-tigers.github.io/career-learnings-directory/) › [Your Career Learnings](https://second-hand-tigers.github.io/<repo>/)_`. Pages under a hub add the hub at the end (`› [The Job Hunt](./Job-Hunt)`), and pages two levels down add both parents.
- **`_Sidebar.md` and `_Footer.md` in the wiki root.** The footer repeats the breadcrumb trail, so mobile readers who land at the bottom of a page still have navigation. The sidebar holds the trail plus your Where to Start and Other Topics links.
- **Cross-link, don't duplicate.** When a topic belongs more naturally on a different page — including one that doesn't exist yet — tease it briefly where it comes up and link forward, rather than writing the same content in two places. Use in-page anchors (`./Page-Name#specific-heading`) when you're pointing at one section of a longer page, not just the page as a whole.
- **`_Related: ..._` footer.** Every substantive page ends with a single italicized line linking to the 2-4 pages it's most connected to, separated by ` · `. This is the page's own local navigation, distinct from the Home page's full topic table.
- **Blank line before every table, list, or blockquote.** GitHub's renderer tolerates a missing one; the GitHub Pages renderer doesn't, and it will fold the table into the paragraph above it.
- **Images:** GitHub's markdown sanitizer strips `style` attributes silently (no error — the effect, like a border, just doesn't render). Bake any border into the image itself before uploading. Use raw HTML for sizing and centering instead, since GitHub *does* respect these:
  ```html
  <p align="center">
    <img width="500" alt="describe the image for screen readers" src="[asset-url]" />
  </p>
  ```
  Set only `width` (omit `height`) so the image scales proportionally without distortion risk. Always write a real `alt` description — these pages are meant to be read by people using screen readers too, not just seen.
- **Naming real people in anecdotes:** initials by default. Full names are the exception, used where the person's identity is already a matter of public record (patent co-inventors, published-paper co-authors) or where the person has agreed to be named. Give full anonymity to anyone in an unflattering anecdote, regardless of how minor.
- **Tables:** use `-` for bullets inside multi-line cells, not `•` — it renders more reliably across GitHub's different markdown contexts. Escape any literal `|` inside cell text as `\|` or it will break the row.
- **Team framing over individual credit.** Where a page describes an accomplishment, default to "as part of a team" phrasing rather than solo credit-taking — and when a specific number of collaborators is known, name that it was a team effort explicitly rather than implying otherwise.
- **Anecdote before framework, when there's a real anecdote to tell.** Leading with the stakes (what went wrong, what it cost) before the practical how-to tends to land better than the reverse — the same "urgency before plan" structure Kotter's change-management writing argues for generally. Not a hard rule — use it when a genuine anecdote exists, don't manufacture one to fit the pattern.
- **Frameworks and assessments (MBTI, Core Strengths, or your own equivalent):** give just enough to be useful in context, and point elsewhere (a book, a citation, an external link) for the full framework rather than reproducing it. A partial, decontextualized version of someone else's assessment framework does readers a disservice.

## GitHub Platform Constraints Worth Knowing Upfront

- **GitHub Free only allows wikis on public repos.** A private repo needs GitHub Pro, Team, or Enterprise for a wiki. This is why every repo in this network is public.
- **Before flipping a repo from private to public** (or before your first push if you started public), check commit history for anything you wouldn't want exposed — credentials, keys, internal-only notes. `git log --all --full-history -- "*.pem"` plus a grep for `BEGIN RSA PRIVATE KEY` is a reasonable first pass if you're not sure.
- **Wikis have a soft 5,000-file limit,** but editing the same page repeatedly does not count against it — a wiki is a git repo under the hood, so repeated saves are just new commits to one file, not new files. The more realistic constraint is per-page size (roughly 0.5MB / ~484,000 characters).
- **If any of your content tracks a versioned artifact** (a simulation model, a changing dataset, anything with its own version numbers) rather than being a static reference page, a separate changelog-table convention exists for that — ask whoever maintains this network for the format, or default to a reverse-chronological table with Version / Date / Author / Summary / Issue(s) columns.

## On Invitation vs. Open Contribution

How new contributors join this specific network (invitation, application, open sign-up) is a separate decision from the structural pattern documented on this page. Don't assume invite-only — or open contribution — is a requirement of the approach itself; it's a choice each organization running this pattern makes independently.

## Starting From the Template

Contributor repos start from the [career-learnings-template](https://github.com/second-hand-tigers/career-learnings-template) repo. Use GitHub's **Use this template** button to create your own `<username>-career-learnings` repo, then follow its [SETUP-GUIDE](https://github.com/second-hand-tigers/career-learnings-template/blob/main/SETUP-GUIDE.md) to finish the setup. If you're piloting this pattern for your own organization, the template is a reasonable starting point to copy as well — just replace the second-hand-tigers links with your own.

## Using This Page With an AI Assistant

If you're using Claude (or another AI assistant) to help draft your wiki pages, you don't need access to anyone else's account, project, or prior conversation to get consistent results. Give the assistant three things:

1. **Your detailed outline** — the topics and content for your own pages. This is yours; nothing here dictates what it should say.
2. **Your repo name** — `<your-github-username>-career-learnings`.
3. **A link to this page** (or paste its content directly if the assistant can't fetch URLs) — so it applies the same breadcrumb, cross-linking, footer, image, and naming conventions used across this network, without reproducing anyone else's actual content.

That's the whole handoff. A prompt along these lines works well as a starting message in a new conversation:

> I'm building the wiki for my `<username>-career-learnings` repo, part of the second-hand-tigers career-learnings network. Please follow the structural and style conventions described here: [link to this page]. My outline is: [outline]. Draft the Wiki Home page and the first topic page, [topic name].

---

_Related: [Career Learnings Directory](https://second-hand-tigers.github.io/career-learnings-directory/) · [Learning Hub](https://second-hand-tigers.github.io/)_

---

**License:** © 2026 William Docter and Second-Hand Tigers. This work is licensed under a [[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)](https://creativecommons.org/licenses/by/4.0/). You may copy, redistribute, remix, and build upon this material, including for commercial purposes, provided you give appropriate credit to William Docter and Second-Hand Tigers and indicate if changes were made. The Second-Hand Tigers logo is not covered by this license. All rights in it are reserved.