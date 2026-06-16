# RemotePower

**Self-hosted fleet monitoring, security posture, and remote operations** for
Linux, Windows, and macOS — with agent and agentless devices, a homelab
integrations layer, and an AI assistant. Single Python backend, no build step.

> Current release: **v4.7.0 "IntegrationsMatters"** — see the
> [v4.7.0 release notes](v4.7.0). Full history in
> [CHANGELOG.md](https://github.com/tyxak/remotepower/blob/main/CHANGELOG.md).

This wiki is generated from the project's `docs/` tree. The repository
[README](https://github.com/tyxak/remotepower/blob/main/README.md) is the
fastest start; the pages below go deep.

---

## Getting started

- **[Install](install)** — Server install (Linux + Docker), client enrolment, optional webterm.
- **[Admin Guide](admin-guide)** — Hardening, daily ops, backup/restore, upgrades.
- **[Deployment map](deployment)** — Which script installs server, agents, satellites, app nodes, HA.
- **[Docker / Compose](compose)** — Run the stack in containers.
- **[HTTPS / TLS](https)** — TLS termination at nginx with acme.sh or Let's Encrypt.
- **[Self-signed TLS](tls-selfsigned)** — Built-in CA + fingerprint-pinned agent TLS.
- **[Upgrading](upgrading)** · **[Troubleshooting](troubleshooting)**

## Agents & devices

- **[Agent commands (Linux)](agent-commands)** · **[Windows client](windows-client)**
- **[Containerized agent](docker-agent)** — Run the agent in a container to monitor its Docker host.
- **[Agentless devices](agentless-devices)** — SNMP/ping/TCP monitoring without an agent.
- **[Bulk operations](bulk-operations)** · **[Host config](host-config)**

## Monitoring & health

- **[Self-monitoring](self-monitoring)** · **[Health score](health-score)** · **[SLA targets](sla)**
- **[Forecasting](forecast)** · **[Needs attention](attention)** · **[Network map](network-map)**
- **[Containers](containers)** · **[Drift](drift)**

## Security

- **[Security model](security)** — Threat model and on-disk data layout.
- **[Security scans](security-scans)** · **[TLS monitor](tls-monitor)**
- **[ACME / certificates](acme)** · **[Mitigation](mitigation)**

## Integrations & automation

- **[Homelab integrations](integrations)** — 26 read-only connectors → Alerts + dashboard.
- **[OPNsense](opnsense)** · **[Scripts](scripts)** · **[Custom scripts](custom-scripts)**
- **[MCP server](mcp)** · **[Webhooks](webhooks)** · **[Terraform / IaC](terraform-api)**
- **[AI assistant](ai)** · **[RAG](rag)**

## Reference

- **[Architecture](architecture)** · **[CMDB](cmdb)** · **[Feature inventory](features)**
- **[REST API](api)** · **[Swagger / OpenAPI](swagger)**
- **[Fleet management](fleet-management)** · **[Scaling](scaling)** · **[Satellites](satellites)**
- **[Keyboard shortcuts](keyboard-shortcuts)**

## Release notes

- **[v4.7.0](v4.7.0)** · **[v4.6.1](v4.6.1)** · **[v4.6.0](v4.6.0)** · **[v4.5.0](v4.5.0)** · **[v4.4.1](v4.4.1)**
- **[Update history](update-history)** · [Full CHANGELOG](https://github.com/tyxak/remotepower/blob/main/CHANGELOG.md)
