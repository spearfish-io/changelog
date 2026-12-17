# Claude auto-connect for Claude Team and Enterprise organizations

Released 2026-12-10.

## What changed

A Claude Team or Enterprise organization can now connect its people to Spearfish automatically. Claude vouches for the
person with a short-lived signed identity assertion, and Spearfish exchanges it for access, so each person does not have
to sign in to the Spearfish connector themselves.

## How to use it

Both sides have to name each other:

- your Claude organization's administrator sets your Spearfish workspace in the connector's settings in Claude;
- your Spearfish workspace is set to trust your Claude organization.

Until your workspace trusts a Claude organization, auto-connect is off for it.

## What it guarantees

- Only people who are already members of your Spearfish workspace can connect, matched by a verified email address. No
  new accounts are created.
- Access is limited to the one workspace named in the connector's settings and cannot be used to reach other
  workspaces.
- Access lasts one hour and is renewed only by a new assertion from Claude.
- Each assertion is accepted once, only from a trusted Claude organization, and only while it is valid.

## Limits

- Only Claude organizations can be trusted for auto-connect.
- Because your workspace's administrator chose to trust the Claude organization, your workspace's own two-factor rule is
  not asked for again when a member connects this way.
