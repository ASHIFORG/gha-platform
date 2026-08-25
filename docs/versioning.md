# Versioning contract

## Consumer reference policy

| Consumer type | Reference | Rationale |
|---|---|---|
| Dev tooling, internal repos | `@v1` | Automatic non-breaking improvements |
| Anything deploying to production | `@<sha>` with a version comment | Immune to a bad major-tag move |
| Anything assuming a cloud role | `@<sha>` plus Dependabot | Supply chain integrity |

Never reference `@main`. This is not a guideline.

## Release process

Conventional Commits drive the version. `fix:` patches, `feat:` minors,
`feat!:` or a `BREAKING CHANGE:` footer majors. release-please opens the
release PR; merging it publishes the tag and moves the floating major.

## Breaking changes

Breaking means removing an input, renaming an input, changing a default,
renaming an output, or changing a permission requirement. Bump the major and
keep the previous major alive for 90 days.

## Emergency rollback

    git tag -fa v1 -m "rollback" v<last-known-good>
    git push origin v1 --force
