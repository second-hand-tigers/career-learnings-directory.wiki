_[← career-learnings-directory](../)_

# Building Your Own Career-Learnings Network Repo & Wiki

This page serves two audiences at once: a contributor setting up their own `<username>-career-learnings` repo inside the second-hand-tigers network, and anyone outside this org who wants to build the same kind of thing for their own group of volunteer professionals. Both get the same content — nothing here is specific to second-hand-tigers in a way that matters to the structure itself, so there's no separate "secret" version.

## The Overall Shape

The network is a small hierarchy, not a flat pile of repos:

- An **org hub** (the "Learning Hub" profile README) is the single switchboard, presenting Topic Areas and Career Learnings as parallel sibling categories.
- A **directory repo** (this one) lists every career-learnings contributor and links out to each of their repos.
- Each **contributor repo** is self-contained: its own README, Wiki, Project board, and `/slides` folder.

The important design choice is what's deliberately *missing*: contributor repos don't link sideways to each other, and they don't link sideways to the discipline-based project repos either. Every cross-repo pointer routes through the hub or the directory instead. That's not an aesthetic preference — it's what keeps the network from becoming an N-to-M maintenance problem as more contributors join. A lateral link from Repo A to Repo B is one more thing that needs updating if B ever moves or gets renamed; an upward breadcrumb to a hub is a single fixed link that never needs touching. Use upward breadcrumbs everywhere, and resist the urge to add sideways ones no matter how convenient they'd be in the moment.

## Naming Convention

Contributor repos are named `<github-username>-career-learnings`. This is finalized for second-hand-tigers, and it's a pattern worth adopting elsewhere too: usernames are already unique, so you get uniqueness for free, and it visibly distinguishes contributor repos from discipline-based project repos, which follow a different pattern (e.g. `chem-eng-projects-MogasDebenz`) on purpose — they're a different kind of thing and don't need to look alike.

Whatever naming convention you pick, decide it early and treat it as settled. Renaming a repo later means finding and fixing every full URL that points into it — cross-links in wiki footers, README call-to-actions, directory table rows — and that cost only grows as more content gets written.

## Repo Layout

Each contributor repo follows the same four-part structure:

- **README.md** — the public front door. Funnel readers toward the Wiki quickly: a short intro, then a prominent call-to-action linking to one or two flagship pages, before any "Why This Exists" framing prose. Don't make people scroll past your mission statement to find the actual content — put a link at the top too, even if a fuller explanation of the Wiki comes later on the page.
- **Wiki** — where the actual content lives, organized as a Home page with a table of topic pages, plus (optionally) a second table for **Job Aids**: reusable checklists, templates, or standalone case studies that don't need the surrounding narrative of a topic page to be useful on their own (this page is an example of one).
- **Project board** — a personal working backlog. A simple three-column board — Not Started → Drafted → Posted — works better for solo content work than GitHub's curated sprint templates, which carry fields (Estimate, Iteration) built for team workflows you don't need. Note that GitHub's built-in "issue closed → move to Done" automation targets a column literally named "Done"; if you rename that column (to "Posted," say), either keep a column named "Done" too or manually repoint the workflow.
- **`/slides`** — source material: the original talk, deck, or notes the content is drawn from, organized by topic subfolder once you have more than a couple.

## Structure vs. Content — What to Copy, What to Make Your Own

Whatever repo you're using as your reference (in this network, that's `badocter-career-learnings`, the pilot) is a reference for **structure only**: the README layout, the breadcrumb pattern, the cross-linking conventions, the image-embedding approach, the two-table Wiki Home. All of that generalizes cleanly to any contributor or any organization.

The actual **topics** on a reference repo are drawn from one specific person's career. They are not a checklist. Your topics — the specific things you wish someone had told you, the specific mistakes that took you years to correct — should come from wherever your own hard-won lessons actually came from. Two contributors in the same network, or two organizations running this same pattern, should end up with visibly different topic lists. If they don't, something's been copied that shouldn't have been.

## Style Conventions

These fell out of building the pilot, aren't enforced by any tooling, and are worth adopting as-is if you want your network's repos to feel like one coherent thing rather than a pile of unrelated wikis:

**Navigation.** Every wiki page except a repo's own Home opens with an italicized breadcrumb back to where it's reached from: `_[← Back to Wiki Home](./Home)_` for a top-level topic page, or `_[← Parent Page Name](./Parent-Page-Slug)_` for a page that's really a sub-page of another (a case study that hangs off the topic page introducing it, rather than off Home directly). Every README opens with a breadcrumb up to its directory.

**Cross-link, don't duplicate.** When a topic belongs on more than one page, tease it briefly where it comes up and link to where it's actually covered — down to a specific section anchor (`./Some-Page#some-heading`) when that's more precise than linking the whole page. Re-explaining the same idea in two places just means one of them drifts out of date.

**Closing footer.** End topic pages with a horizontal rule and a `_Related: ..._` line linking to whatever else they connect to thematically.

**Images.** GitHub's markdown renderer silently strips `style` attributes from wikis and READMEs — don't lose time chasing why a border or size isn't rendering. Use plain HTML instead:

```html
<p align="center">
  <img width="500" alt="describe the image for accessibility" src="..." />
</p>
```

Set `width` only and let height auto-scale, so you don't distort the image. Bake any border into the image file itself before uploading. For anything that isn't your own original material — a meme, a personal photo — add a short italic caption saying what it is and why you're comfortable using it.

**Naming people.** Default to initials for anyone you mention who isn't a public figure in that context — a mentor, a colleague, a predecessor. Two exceptions: use someone's actual name if it's genuinely what they go by (a real nickname is different from an initialism chosen for privacy), and use full legal names when citing something genuinely public tied to them — a patent, a published paper — even if you refer to the same person by initials elsewhere in the same narrative. If an anecdote reflects poorly on someone, leave them unnamed entirely, not even initials.

**Tables.** Use them for anything genuinely tabular — stage models, comparison frameworks, received/provided breakdowns — rather than forcing it into prose. Use `-` for bullets inside table cells, not `•`, for more reliable rendering across GitHub's markdown contexts.

## GitHub Platform Constraints Worth Knowing Upfront

- **Private repos are fine on GitHub Free — private-repo *Wikis* are not.** The Wiki feature specifically requires a public repository on Free (Team/Enterprise lift this). If a repo needs a Wiki, it needs to be public, full stop.
- **Check history before flipping a repo to public.** Search commit history for anything that shouldn't be exposed — credentials, tokens, keys — before changing visibility. `git log --all --full-history -- "*.pem"` and a grep for common key-file markers is a reasonable first pass.
- **If your content ever includes a versioned technical deliverable** (a model, a tool, anything with its own release history), there's a separate changelog-table convention for that — a reverse-chronological summary table with `Fix:`/`Add:`/`Update:`/`Remove:` bullet prefixes and a banner line pinning the current "official" version separately from "latest." It's overkill for ordinary wiki content; only reach for it if you actually have something versioned to track.

## On Invitation vs. Open Contribution

This network currently invites contributors individually rather than taking open applications — that's a choice about *this* org, not a requirement of the pattern itself. Nothing about the structure above depends on how contributors are recruited; an open-application model works just as well with the same repo layout, naming convention, and style guide. Pick whichever recruitment model fits your own group.

## Still Evolving

Whether contributor repos eventually become formal GitHub template repos, rather than being set up by hand each time, is still an open question here — worth deciding once enough contributors exist to know what actually needs templating versus what benefits from starting fresh each time.
