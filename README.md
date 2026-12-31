# Arnold Cartagena

I’m a Senior AI Enablement Engineer at [vCluster](https://www.vcluster.com). I build infrastructure for AI agents and help teams evaluate what those agents do.

In my own lab, I study how operating systems and virtual machines keep workloads apart. I publish the experiments at [Edictum Labs](https://edictum.ai).

[LinkedIn](https://www.linkedin.com/in/arnold-cartagena) · [CV](https://cv.arnoldcartagena.com) · [Research archive](https://edictum.ai/notes)

## Selected research

**[A lab-assisted Firecracker escape, one dependency at a time](https://edictum.ai/notes/firecracker-guest-to-host-lab)**

With help from the host, a command from my Firecracker guest ran as root through a known Linux kernel bug. The full run worked once. I couldn’t repeat it after a reboot.

**[A macOS kernel panic that waits for an admin to run DTrace](https://edictum.ai/notes/dtrace-plant-and-wait)**

Apple credited Matt Suiche and me for [CVE-2026-112476](https://support.apple.com/en-us/149230). The write-up explains why the crash only appeared when an administrator ran a tracing tool.

**[Mind the GAP](https://arxiv.org/abs/2602.16943)**

Ariane Teixeira and I studied whether a model that refuses a request in text also refuses to act through a tool. [Benchmark](https://github.com/acartag7/gap-benchmark)

## Open source

| Project | What it does |
| --- | --- |
| [Edictum](https://github.com/edictum-ai/edictum) | Checks an agent’s tool calls against policy before execution. Available in Python, [TypeScript](https://github.com/edictum-ai/edictum-ts) and [Go](https://github.com/edictum-ai/edictum-go). |
| [mcp-sso](https://github.com/acartag7/mcp-sso) | Connects remote MCP servers to an organization’s identity provider. |
| [Captatum](https://github.com/acartag7/captatum) | Fetches web content for agents and records where it came from. |
| [Qratum](https://github.com/acartag7/qratum) | Stores and searches AI coding sessions locally. |
| [Engineering OS](https://github.com/acartag7/engineering-os) | Collects the specifications, review practices and checks I use to ship software. |
