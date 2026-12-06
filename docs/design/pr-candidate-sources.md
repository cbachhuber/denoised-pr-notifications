# Design: finding the pull requests to look at

Status: proposal

Closes the gaps listed under the [`gap` label](https://github.com/cbachhuber/denoised-pr-notifications/issues?q=is%3Aissue+state%3Aopen+label%3Agap):

| Priority | Issues |
| --- | --- |
| Must close | [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) @-mention in inline review comment |
| Preferably | [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4) replies after I joined someone else's conversation |
| Nice to close | [#38](https://github.com/cbachhuber/denoised-pr-notifications/issues/38) mention in PR description, [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36) mention in review body, [#41](https://github.com/cbachhuber/denoised-pr-notifications/issues/41) reviews drafted long before submitting |
| Separate | [#33](https://github.com/cbachhuber/denoised-pr-notifications/issues/33), [#37](https://github.com/cbachhuber/denoised-pr-notifications/issues/37) handle matching; [#40](https://github.com/cbachhuber/denoised-pr-notifications/issues/40) team mentions, which becomes cheap afterwards |

## Problem

`pr-notify` only looks at pull requests returned by the search `is:pr involves:<me> updated:>…`.
The reporting rules are fine, but the search misses pull requests:

- It does not index @-mentions in inline review comments ([#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34)) or review bodies ([#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36)).
- A new comment does not count towards `commenter:`/`involves:` until the pull request itself changes, e.g. by being closed ([#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4)).

### Probe results

On github.com, `alice` opened three pull requests; `me` commented on one, then `bob` replied, mentioned `me` in an inline comment, and mentioned `me` in a review body.
Polled every ~20 s for 6 minutes:

| Source | [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4) reply after I joined | [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) inline mention | [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36) review-body mention |
| --- | --- | --- | --- |
| Search `involves:` / `mentions:` / `commenter:` | never | never | never |
| Notifications API (`/notifications?all=true`) | ✅ at the first poll (`comment`) | ✅ (`mention`) | ✅ (`mention`) |
| GraphQL `repository.pullRequests(orderBy: UPDATED_AT)` | ✅ `updatedAt` moved straight away | ✅ | ✅ |
| GraphQL `user.issueComments(last: N)` | ✅ my comment listed straight away | – | – |

GitHub's own records are up to date straight away, while the search index only catches up when the pull request changes in some other way.

## Proposal: separate "which PRs to look at" from "what to report"

Search stops deciding which pull requests are looked at.
It becomes one of several *candidate sources*; the reporting rules in `collect_events` stay ours.

```mermaid
flowchart LR
    subgraph sources["Candidate sources, per recipient"]
        S["1. Search<br/>is:pr involves:&lt;me&gt;"]
        N["2. Notifications API<br/>(optional per-recipient token)"]
        W["3. Local watchlist<br/>state/&lt;login&gt;/watchlist"]
    end
    S --> U["Union of PR ids,<br/>deduplicated across recipients"]
    N --> U
    W --> U
    U --> F["One batched GraphQL fetch<br/>nodes(ids:), shared token"]
    F --> C["collect_events(pr, me)<br/>per recipient"]
    C --> T["Teams cards"]
```

### 1. Search, kept

Still the cheap way to find new pull requests and new repositories: my own pull requests, mentions in conversation comments, and mentions in descriptions, which search does index ([#38](https://github.com/cbachhuber/denoised-pr-notifications/issues/38)).

### 2. Notifications API, optional per recipient

`GET /notifications?all=true&participating=true&since=<last run − lookback>`

- Only the subject URL (`…/repos/<owner>/<repo>/pulls/<n>`) is used, as a signal that the pull request changed.
  `reason` is ignored, because it sticks at `review_requested` for CODEOWNERS team requests, which is why the project avoided this API in the first place.
- `all=true` keeps it working after the user has read the notification on GitHub.
- Notifications only exist for the account that owns the token, so each recipient who wants this supplies their own token, with **only** the `notifications` scope (see [Token scopes](#token-scopes)).
  The shared token does the fetching.
- Closes [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) and [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36), and covers [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4) as well.

### 3. Local watchlist

New state `state/<login>/watchlist` holds PR node ids with their last-seen `updatedAt`.

- **Added:** every pull request I author, every pull request where a fetch shows a comment by me, and the pull requests from `user(login).issueComments(last: 20)`, which is up to date straight away.
- **Each run:** one cheap `nodes(ids:) { ... on PullRequest { updatedAt state } }` query (about 1 point), then a full fetch only of those with a newer `updatedAt`.
- **Removed:** pull requests closed or merged for longer than `SEEN_RETENTION`, or with no activity for N days.
- Closes [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4) for every recipient, with or without a notifications token.
  Joining only through an inline comment is still caught by the notifications source.

```mermaid
sequenceDiagram
    participant R as pr-notify run
    participant WL as watchlist file
    participant GH as GitHub GraphQL
    R->>GH: user(login).issueComments(last: 20)
    GH-->>R: PRs I recently commented on
    R->>WL: add new PR ids
    R->>GH: nodes(ids) { updatedAt state }
    GH-->>R: cheap freshness check
    R->>GH: full fetch of PRs with newer updatedAt
    R->>WL: store updatedAt, drop PRs closed long ago
```

### Fetching once for everyone

Today each recipient runs its own search and fetch.
Instead, all candidate ids of all recipients are fetched in one batched `nodes(ids:)` query with the shared token, which saves GraphQL budget.
Pull requests the shared token cannot see are skipped and logged.

### Rule changes in `collect_events`

- **[#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36):** move the mention check out of `if is_my_pr`, so a review on someone else's pull request is reported when its body mentions me.
  Plain approvals and change requests there stay ignored.
- **[#38](https://github.com/cbachhuber/denoised-pr-notifications/issues/38):** request `body`, `createdAt` and `lastEditedAt` of the pull request.
  A description mention becomes a new event kind, timed at `lastEditedAt or createdAt`, linking the pull request, with the author or last editor as the actor.
  Its de-duplication key must differ from the merge event's, e.g. `f"{url}#description@{edited_at}"`.
- **[#41](https://github.com/cbachhuber/denoised-pr-notifications/issues/41):** use `submittedAt` for reviews and `pullRequestReview.submittedAt` for inline review comments, both for the "is it new?" filter and the card time.
  Independent of everything else.
- **[#33](https://github.com/cbachhuber/denoised-pr-notifications/issues/33)/#37:** one `is_addressed_to_me` regex, `(?<![\w-])@{me}(?![\w/-])` with `re.IGNORECASE`.
- **[#40](https://github.com/cbachhuber/denoised-pr-notifications/issues/40), later:** team mentions arrive through the notifications source (`team_mention`); matching them needs my team list, `GET /user/teams`, which the shared `repo` token can read.

### Configuration

`recipients.toml` gains an optional per-recipient token; the plain form keeps working:

```toml
bob = 'https://…'
alice = { webhook = 'https://…', notifications_token = 'ghp_…' }
```

The file stays `chmod 600`, as it already holds the webhook URLs, which are secrets too.

## Token scopes

```mermaid
flowchart TB
    subgraph shared["Shared machine token, classic, repo"]
        A1[Search]
        A2[PR detail fetch]
        A3[Watchlist freshness check]
        A4["Team list, GET /user/teams"]
    end
    subgraph personal["Per-recipient token, classic, notifications only"]
        B1["GET /notifications<br/>subject URLs only"]
    end
    B1 -- "PR ids" --> A2
```

Only the notifications endpoints require a **classic** personal access token.
Fine-grained tokens, GitHub App tokens and the Actions `GITHUB_TOKEN` cannot call them.
`GET /notifications` accepts the `notifications` or `repo` scope.

### What a classic token with only the `notifications` scope can and cannot do

Tested on github.com and quantumsystems.ghe.com, read-only:

| Action | github.com | GHE |
| --- | --- | --- |
| List notifications (`all=true`), including subject URLs | ✅ | ✅ |
| List threads from **internal** repositories | n/a, enterprise only | ✅ |
| List threads from **private** repositories | not tested, no private notifications | ✅ |
| Same thread ids as a `repo` token lists | ✅ | ✅ |
| Fetch a public pull request (GraphQL) | ✅ | – |
| GraphQL search, `viewer.issueComments` | ✅ | – |
| Fetch a private or internal pull request (REST or GraphQL) | ❌ `NOT_FOUND` / 404 | ❌ 404 |
| `GET /user/teams` | ❌ 404 | – |

According to [GitHub's scope documentation](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps), the `notifications` scope also grants marking threads as read, watching and unwatching repositories, and reading, writing and deleting thread subscriptions.

If such a token leaks, it exposes:

- notification threads: repository names, pull request and issue titles, reasons
- marking threads as read or done, changing subscriptions, watching and unwatching repositories

It does **not** expose code, comment bodies or diffs, and gives no write access to repositories.

Internal repositories report `private: true` in the notification list, which does not matter, as only the subject URL is used.

## Coverage

| Issue | Closed by | Needs a per-recipient token |
| --- | --- | --- |
| [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) | Notifications source; mention rule already covers inline threads | yes |
| [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4) | Watchlist; notifications source for recipients with a token | no |
| [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36) | Notifications source and the rule change | yes |
| [#38](https://github.com/cbachhuber/denoised-pr-notifications/issues/38) | Rule change only | no |
| [#41](https://github.com/cbachhuber/denoised-pr-notifications/issues/41) | `submittedAt` | no |
| [#33](https://github.com/cbachhuber/denoised-pr-notifications/issues/33), [#37](https://github.com/cbachhuber/denoised-pr-notifications/issues/37) | Regex | no |
| [#40](https://github.com/cbachhuber/denoised-pr-notifications/issues/40) | Notifications source and team list | yes |

## Alternatives considered

1. **Everyone's `repo` token on the shared machine.**
   Rejected: nobody wants a full-access token on someone else's machine.
2. **Each person runs their own instance** with `run.sh` and their own `gh` token.
   No shared tokens, full coverage, and it already works today.
   The shared machine then serves only people who accept reduced coverage.
3. **No per-recipient token at all.**
   Search plus the watchlist close [#4](https://github.com/cbachhuber/denoised-pr-notifications/issues/4), but not [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) or [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36).
4. **Scan configured repositories** with `repository.pullRequests(orderBy: UPDATED_AT)` and the shared token.
   Covers [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) and [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36) without personal tokens, but needs a repository list, and in large monorepos most `updatedAt` changes come from CI pushes and labels, each costing a full fetch.
   Could be an opt-in source for small repositories.
5. **An OAuth app asking only for `notifications`**, authorised once by each person through the device flow.
   Same token as the proposal, just nicer onboarding.
   GitHub App tokens cannot call the notifications API, so it has to be an OAuth app.

## Order of implementation

```mermaid
flowchart LR
    P1["1. #41 submittedAt<br/>#33/#37 regex"] --> P2["2. #38, #36 rule changes<br/>drop known_gap markers"]
    P2 --> P3["3. Candidate sources:<br/>search + watchlist,<br/>shared fetch, closes #4"]
    P3 --> P4["4. Notifications source,<br/>recipients.toml tokens,<br/>closes #34, #36"]
```

## Open points

- Whether recipients without a notifications token should be warned that [#34](https://github.com/cbachhuber/denoised-pr-notifications/issues/34) and [#36](https://github.com/cbachhuber/denoised-pr-notifications/issues/36) are not covered for them.
- Watchlist expiry, N days without activity.
- An e2e scenario for [#41](https://github.com/cbachhuber/denoised-pr-notifications/issues/41): start a pending review, wait past `SEARCH_LOOKBACK`, then submit.
