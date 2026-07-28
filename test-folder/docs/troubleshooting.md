# Troubleshooting

## The bot does not respond in a connected channel

Confirm the bot is still a member of the channel — removing and re-adding the app clears
its membership. If the channel was converted from public to private, the app must be
re-invited explicitly.

## A GitHub knowledge source fails to index

Check three things in order:

1. **App access** — the GitHub App must have access to the specific repository, not just
   the organisation. Grant it from GitHub → Settings → Applications → Configure.
2. **Repository content** — a repository with no indexable files completes with zero
   chunks and yields no answers.
3. **Folder path** — if a folder path is set, verify it exists on the default branch.
   A path that does not resolve produces an empty index rather than an error.

## Search returns no results after indexing

Indexing is asynchronous. A source shows *indexing* until its job finishes; answers only
draw on completed sources. If a source reports *complete* but search stays empty, confirm
the source is enabled and that its collection is in scope for the asking channel.

## Duplicate requests appear for one Slack thread

This usually means two apps are installed in the same workspace. Remove the older
installation; request threads created by it are not migrated automatically.

## SLA timers look wrong

SLA timers use the business schedule attached to the collection, not the workspace
default. A collection with no explicit schedule inherits the workspace one, which may sit
in a different timezone than expected.
