# github-pr

> [!NOTE]
> **Archived:** This repository was a May 2018 design stub for counting open pull requests per user across a GitHub organization. It was never implemented and is now archived because its core functionality is superseded by the official [GitHub CLI (`gh`)](https://cli.github.com/) and GitHub's GraphQL API.

## Original Goal

Determine how many pull requests are open per user and per repository across an organization, along with review load and basic PR statistics.

## Modern `gh` CLI Equivalents

### Open PRs assigned to you or requesting your review

```bash
# Open PRs assigned to you in an organization
gh search prs --owner <org> --state open --assignee @me --json repository,number,title,url

# Open PRs requesting your review in an organization
gh search prs --owner <org> --state open --review-requested @me --json repository,number,title,url
```

### Count open PRs per repository for a user

```bash
gh search prs --owner <org> --state open --assignee <user> --limit 1000 --json repository \
  --jq 'group_by(.repository.nameWithOwner) | map({repo: .[0].repository.nameWithOwner, count: length}) | sort_by(-.count)'
```

### Org-wide PR & review queries (GraphQL)

Use `gh api graphql --paginate` instead of manual REST `Link`-header pagination and per-PR review fan-out:

```bash
gh api graphql --paginate -f org='<org>' -f query='
  query($org: String!, $endCursor: String) {
    organization(login: $org) {
      repositories(first: 50, after: $endCursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          nameWithOwner
          pullRequests(states: OPEN) { totalCount }
        }
      }
    }
  }'
```

### Interactive PR & review dashboard

For a live terminal dashboard of open PRs and review requests, see the [`gh-dash`](https://github.com/dlvhdr/gh-dash) extension:

```bash
gh extension install dlvhdr/gh-dash
```
