<p><a href="https://signalgatingprotocol.github.io"><img src="assets/run.svg" alt="Twelve alerts go in. A priority gate stops six, a repeat gate stops three, and three reach the agent." width="100%" /></a></p>

Signal Gating is a Python library that sits between your agents. Gates decide which messages each agent sees. Every decision is recorded.

[Docs](https://signalgatingprotocol.github.io) · [Python SDK](https://github.com/signalgatingprotocol/python-sdk) · [Community](https://github.com/signalgatingprotocol/community) · [Discussions](https://github.com/orgs/signalgatingprotocol/discussions)

## Run it

```bash
uvx --from git+https://github.com/signalgatingprotocol/python-sdk signal-gating demo
```

This is the run in the picture, recorded at [`1c8e699`](https://github.com/signalgatingprotocol/python-sdk/tree/1c8e699b723990ae8261bf8fdcee06faaf9606ea). The alerts are made up. You need [uv](https://docs.astral.sh/uv/) and Git. To build your own, [start here](https://signalgatingprotocol.github.io/start/).

## The four parts

| Part | What it does |
| --- | --- |
| [Signal](https://signalgatingprotocol.github.io/guides/signals/) | A message with a type. It cannot be changed once made. |
| [Gate](https://signalgatingprotocol.github.io/guides/gates/) | Passes a signal, changes it or drops it. |
| [Agent](https://signalgatingprotocol.github.io/guides/agents/) | Receives signals and acts on them. |
| [Mesh](https://signalgatingprotocol.github.io/guides/mesh/) | Connects agents and carries signals between them. |

## What it does not do

It runs inside one Python program. It does not retry, sandbox your tools or connect machines. It is an early release and names may change. Read the [limits](https://signalgatingprotocol.github.io/limits/) before you build on it.

Found a security problem? [Report it privately](https://github.com/signalgatingprotocol/.github/blob/main/SECURITY.md).
