---
name: Sandscale
description: When to move work to a Sandscale box, and the Sandscale MCP tools to do it with.
applyTo: '**'
---

# Sandscale

Sandscale gives you isolated cloud computers (microVM boxes) through its MCP server `sandscale`. Move work there when it is heavy or risky for this machine: full builds, whole test suites, dependency installs, Docker, untrusted or downloaded code, long jobs, browser automation, many experiments in parallel. Quick reads and edits stay here.

How: `sandscale_capabilities` once (plan, sizes, templates, network, regions), then `sandbox_create`, `sandbox_upload_folder`, `sandbox_run`, and `sandbox_stop` for every box you started. Find any other operation with `sandscale_search` and run it with `sandscale_read` or `sandscale_call`.

Boxes have no network unless you ask: `allowlist` (the organization's hosts and package registries, every plan) or `full` (open web on ports 80 and 443, Pro and up, where offered). For hours left and what ran, read `sandscale_usage_get` and `sandbox_compute_activity_get`. Secrets never go through the chat: Vault gives a box its values by reference. This server runs boxes in `us1` only; `eu1` (Europe) is reached with the `sandscale` CLI (`--region eu1`), an SDK or the API, and has limits: boxes up to 4 vCPU, no object storage, no preview links, no desktop.

The server decides every limit and permission. A refusal says why and what to do next: pass it on to the person; never work around it.

Tools of the `sandscale` MCP server you will use most:

- `sandscale_capabilities`: the plan, box sizes, templates and network modes, once per session.
- `sandbox_create`: start a box (`template_id`, `cpu_count`, `mem_mb`, `network`).
- `sandbox_upload_folder` and `sandbox_upload_file`: send the project or a file to the box.
- `sandbox_run`: run a command; call it again with its `run_id` while it is still running.
- `sandbox_output`: part of a long output (`view: errors` for the failures).
- `sandbox_download_file`: bring a result back.
- `sandbox_stop`: stop every box you started when the work is done.
- `sandscale_search`, then `sandscale_read` or `sandscale_call`: any other operation, such as `sandbox_instances_fork` for parallel experiments.
