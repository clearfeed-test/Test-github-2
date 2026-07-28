# Getting Started

## Creating your first workspace

Sign in with your work email, then choose **Create workspace**. Workspace names must be
unique within your organisation and can be renamed later from Settings → General.

Every workspace starts with a default collection called *General*. Requests that arrive
without a matching routing rule land in this collection.

## Connecting a Slack channel

1. Open **Settings → Channels**.
2. Select **Add channel** and pick the Slack channel to connect.
3. Choose whether the channel is internal or shared with a customer.
4. Confirm. The bot posts a short confirmation message in the channel.

A channel can belong to only one collection at a time. Moving a channel between
collections preserves its request history.

## Inviting teammates

Teammates can be invited individually by email or in bulk via CSV upload. Invited users
receive a role of *Member* by default; only *Admins* and *Owners* can change integration
settings or billing details.

## Setting business hours

Business hours drive SLA calculations. Configure them under
**Settings → Business Schedule**. Each schedule supports multiple timezones, and holidays
can be imported per region.
