---
name: blog
description: Draft, tidy up, and publish a post to georgenixon.co.uk (Hugo + terminal theme). Use when George wants to write a new post, turn rough notes or a brain-dump into a post, edit an existing post, or ship any of that as a pull request. Triggers on "write a post", "blog this", "tidy this up into a post", "publish this".
---

# Blogging on georgenixon.co.uk

This is a Hugo site using the `terminal` theme (a git submodule at `themes/terminal`).
Posts are plain markdown files — there is no CMS and no API. Everything is done by
editing files and pushing a branch.

## Where things go

- Posts live in `content/posts/<slug>.md`.
- Slug is kebab-case, derived from the title: "Ramblings on neurotypes" → `ramblings-on-neurotypes.md`.
- Images and other static assets go in `static/`, referenced from posts as `/thing.png`.

## Front matter

Use **YAML** front matter, matching the existing posts. Ignore `archetypes/default.md`
— it emits TOML and `draft = true`, which is not what the real posts do.

```yaml
---
title: "Sentence case, not Title Case"
date: 2026-08-21T09:00:00+01:00
draft: false
tags: ["opinion"]
---
```

- `title`: sentence case. Only capitalise proper nouns.
- `date`: today, `+01:00` (UK). Time of day doesn't matter much — 09:00 is fine.
- `draft`: `false` unless George says otherwise. A draft won't build into the site.
- `tags`: lowercase, few, reused across posts where possible. Existing tags: `meta`,
  `opinion`, `neurodivergence`.

## Voice

Read `content/posts/` before writing — the existing posts are the reference, not this
description of them. Broadly, though:

- First person, British English, conversational. Contractions are fine.
- Confident but not grand. The site's subtitle is self-deprecating; posts should be too.
- Short. These are notes worth keeping, not essays. If it's over ~600 words, ask whether
  it wants to be two posts.
- No SEO padding, no "In today's fast-paced world", no summary paragraph restating what
  was just said.

**When tidying up George's rough notes**: fix grammar, punctuation and sentence flow, and
add structure (headings, lists) where it genuinely helps. Do *not* smooth out the voice,
swap his word choices for safer ones, or add claims and caveats he didn't make. The
argument that arrives should be the one he wrote. When a sentence is ambiguous, keep his
phrasing rather than guessing at a cleaner meaning.

## Checking it builds

`hugo` is not guaranteed to be installed in the session. If it is:

```bash
hugo --minify    # builds into ./public — should exit 0 with no errors
```

If the theme submodule is missing (`themes/terminal` is empty), the build fails:

```bash
git submodule update --init --recursive
```

If Hugo isn't available, don't install it just to check a prose-only change — front
matter and markdown that match the existing posts will build fine.

## Shipping it

Branch, commit, push, open a PR — never commit to `master` directly. `master` is the
deploy branch: `.github/workflows/deploy.yml` builds and FTPs to HawkHost on every push
to it, so anything merged is live immediately.

```bash
git checkout -b <branch>
git add content/posts/<slug>.md
git commit -m "Add blog post: <Title>"
git push -u origin <branch>
```

Then open a PR as ready for review. Note that no CI runs on pull requests — the deploy
workflow is `push` to `master` only — so a broken build won't be caught before merge.
