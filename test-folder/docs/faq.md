# Frequently Asked Questions

## How long is request history retained?

Request history is retained for the lifetime of the workspace. Deleting a channel hides
its requests from the inbox but does not purge them; contact support if you need a hard
deletion for compliance reasons.

## Can one Slack channel serve two customers?

No. A channel maps to exactly one customer record. If two customers share a channel,
create a separate channel for each so that reporting and SLA attribution stay accurate.

## Why does a request show no assignee?

Requests remain unassigned until either a routing rule matches or a teammate claims it.
Unassigned requests still count towards first-response SLA, so configure a default
assignee for collections that need guaranteed coverage.

## Do knowledge sources re-index automatically?

Knowledge sources with auto-reindex enabled refresh on a fixed schedule. Sources without
it must be re-indexed manually from the knowledge base screen. Changing the source
location — for example pointing a GitHub source at a different repository — always
triggers a fresh index.

## What happens when an integration token expires?

Sync pauses and an alert appears on the integrations screen. Reconnecting the integration
restores sync from the point it stopped; no messages are lost during the pause.
