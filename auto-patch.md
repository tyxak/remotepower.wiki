# Auto-patch

**Patching → Auto-patch** applies package updates **automatically on a schedule**
across a group, tag, site, or the whole fleet — hands-off patching with guardrails.

## Policies

A policy has:

- **Target** — a group, tag, site, or the whole fleet.
- **Schedule** — a cron expression (server timezone), validated on save.
- **Reboot** — whether to reboot after upgrades that require it.
- **Enabled** — toggle a policy without deleting it.

At each scheduled run, the policy queues an upgrade to every matching host
through the audited [command pipeline](agent-commands).

## Guardrails

- Queued upgrades **respect [maintenance windows](maintenance) and device
  quarantine** — a quarantined or out-of-window host is skipped, not forced.
- Upgrades ride the same per-host permission and 4-eyes controls as a manual
  patch from the [Patch Report](patches).

## When to use which

- **Auto-patch** — recurring, unattended upgrades on a cadence.
- **[Rollouts](rollouts)** — a one-off upgrade you want staged in canary →
  pilot → broad rings with verification between them.
- **[Patches](patches)** — ad-hoc, see-what's-pending and install now.

## Permissions

Creating / editing / enabling auto-patch policies is admin-only; each policy run
and its per-host upgrades are audit-logged.
