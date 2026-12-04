---
name: nuxt-weekly
description: Write a Markdown report of posva's GitHub activity for the week. Optional instructions add repositories, topics, or dates.
user-invocable: true
disable-model-invocation: true
argument-hint: "[extra repositories, topics, or dates]"
---

# Nuxt weekly

Report the GitHub activity of `posva` from Monday to today (local time). The
invocation instructions can add repositories or change dates and emphasis.

## Gather

```sh
since=$(date -v-mon +%F)
R=(-R nuxt/nuxt -R vuejs/router -R vuejs/core -R vuejs/pinia -R posva/pinia-colada)
f=repository,number,title,url,state
gh search prs    "${R[@]}" --author posva --merged-at ">=$since" -L 200 --json $f
gh search prs    "${R[@]}" --author posva --state open --updated ">=$since" -L 200 --json $f
gh search prs    "${R[@]}" --reviewed-by posva --updated ">=$since" -L 200 --json $f,author
gh search issues "${R[@]}" --involves posva --updated ">=$since" -L 200 --json $f
gh search commits "${R[@]}" --author posva --author-date ">=$since" -L 200 --json sha,repository,commit,url
```

- `--updated` and `--reviewed-by` only give candidates. `--reviewed-by` also
  returns posva's own PRs: remove them. To make sure that the action occurred in
  the period, use `gh pr view N -R OWNER/REPO --json reviews,comments` and
  `gh api repos/OWNER/REPO/issues/N/events` (closes, labels). Drop the items
  that do not pass. `gh --jq` has no `--arg`: put the date in the filter.
- `release:` commits show the releases. Read them with
  `gh release view TAG -R OWNER/REPO` for the summary.
- For important PRs, read `gh pr diff` to describe the impact correctly.
- Count each change once: most commits belong to a merged PR.
- Show PRs from other authors as reviews, not as posva's work.
- Report fetch failures.

## Write

The report is a comment for the Nuxt weekly meeting discussion, in posva's
voice. It must be ready to paste. Put the covered dates in an HTML comment on
the first line.

- Start with `**Eduardo**:`. Group by project (`Vue Router:`, `Pinia Colada:`,
  `Nuxt:`), not by repository. Skip projects with no news.
- Releases first, all in one bullet: link each version to its release page.
  Give the reason for unusual releases (backport, hotfix, CVE).
- One bullet for each topic, not for each PR. Join related PRs:
  "Many scroll restoration fixes (native hash links, vapor components)".
- Say what it is for in a short clause: "to bring back `addRoute()`",
  "so Nuxt can reuse them instead of keeping a copy".
- Put links after the text as `<url>`. Do not copy PR titles or numbers.
- Use backticks for API names (`createDynamicResolver()`). Use bold only for
  the main items and for requests (**Feedback welcome**).
- Put open PRs in a nested `Work in progress:` list.
- Show how router and Colada work helps Nuxt.
- If a decision needs input, ask for feedback, and give posva's opinion
  ("I think we should …").
- Omit tests, docs, chores, triage and small reviews. Mention a review only if
  it is substantial. A big cleanup can be one bullet with a list of links.
- Use first person, a relaxed tone and short sentences. Do not use marketing
  words. Use emojis rarely.

Example:

```md
**Eduardo**:

Vue Router:

- Released [v5.5.0](https://github.com/vuejs/router/releases/tag/v5.5.0), [v5.5.1](https://github.com/vuejs/router/releases/tag/v5.5.1) and [v4.6.5](https://github.com/vuejs/router/releases/tag/v4.6.5) (backport of path param matching fixes for CVE)
- **Vapor mode** support in 5.5.2: <https://github.com/vuejs/router/pull/2944>
- Work in progress:
  - `createDynamicResolver()` to bring back `addRoute()` and `removeRoute()` with the experimental router: <https://github.com/vuejs/router/pull/2963>

Nuxt: working on a module to use the experimental router in Nuxt. Aligning missing pieces:

- Exposed some internal helpers (`_parseURL`, `_stripBase`) so Nuxt can reuse them instead of keeping a copy
  - Draft: <https://github.com/nuxt/nuxt/pull/37171>. **Feedback welcome**: `navigateTo()` accepts encoded paths, which is the opposite of `router.push()`. I think we should align with vue-router and warn in dev.
```

Save to `~/reports/nuxt-weekly/$(date +%F)-nuxt-weekly.md` (create the
directory). If the file exists, use `$(date +%F-%H%M%S)-nuxt-weekly.md`.

## Open

```sh
rex split -b "$REX_BLOCK" -- nvim "$report_path" ||
  rex window new -s "$REX_SESSION" nuxt-weekly -- nvim "$report_path"
```

Give the report path. Tell if the editor did not open.
