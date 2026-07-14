# intar-dev

intar is a hands-on DevOps training platform built around real scenarios.
It is built by [Stefan Ruzitschka](https://icepuma.dev).

I would love to partner with companies that can donate bare metal servers to help run the scenario VMs that power the training experience. If that sounds interesting, please reach out at [marketing@intar.dev](mailto:marketing@intar.dev).

> Most of the code is currently created using [Codex](https://openai.com/codex/) with [GPT-5.6 Sol](https://openai.com/index/previewing-gpt-5-6-sol/) and [Claude Code](https://claude.com/claude-code) with [Claude Fable 5](https://www.anthropic.com/news/claude-fable-5-mythos-5), but it is deeply tested by humans.

All development happens in a single mono-repo: [`intar-dev`](https://github.com/intar-dev/intar-dev). It contains the Rust workspace for the agent, kino (the probe service for checking scenario VMs), stargate (the gateway layer for browser and SSH terminal access), and shared contracts, as well as the Cloudflare-hosted web/control plane.

## Sponsors
<p>
  <a href="https://www.hetzner.com/?mtm_campaign=intar-dev&mtm_medium=referral&mtm_content=sponsoring_link"><img height="60" alt="hetzner-logo" src="https://github.com/user-attachments/assets/57cf6234-81ca-4493-888b-7a381c843cc2" /></a>&nbsp;&nbsp;&nbsp;<a href="https://namespace.so"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/namespace-logo-dark.png" /><img height="60" alt="namespace-logo" src="./assets/namespace-logo-light.png" /></picture></a>
</p>
