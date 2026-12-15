<p align="center">
  <img src="https://raw.githubusercontent.com/harnessprotocol/.github/main/profile/assets/banner.png" alt="Harness Protocol. One portable format for your coding agent setup." width="100%">
</p>

The Harness Protocol is an open specification for one file, `harness.yaml`, that describes an AI coding agent's setup: plugins, skills, MCP servers, environment variables, instructions, permissions and policy. A tool that implements the spec writes it out in each agent's own format.

**[Quickstart](https://harnessprotocol.io/docs/getting-started/quickstart)** · [Specification](https://harnessprotocol.io/docs/specification) · [harnessprotocol.io](https://harnessprotocol.io)

## Try it

```yaml
$schema: https://harnessprotocol.io/schema/v1/harness.schema.json
version: "1"
metadata:
  name: my-project
  description: Shared agent setup for this repository.
mcp-servers:
  filesystem:
    transport: stdio
    command: npx
    args: ["-y", "@modelcontextprotocol/server-filesystem", "."]
```

Save it as `harness.yaml`, then preview what it would configure (Node.js 24 or later, nothing is written):

```bash
npx @harnessprotocol/cli apply harness.yaml
```

## Repositories

| Repository | Go here to |
|------------|------------|
| [harness-protocol](https://github.com/harnessprotocol/harness-protocol) | Read the spec, or propose a change |
| [harness-kit](https://github.com/harnessprotocol/harness-kit) | Use the protocol: the `harness` CLI and desktop app |
| [homebrew-tap](https://github.com/harnessprotocol/homebrew-tap) | `brew install harnessprotocol/tap/harness-kit` |
| [harnessprotocol.io](https://github.com/harnessprotocol/harnessprotocol.io) | Fix something on the website |

## Status

| Layer | What it does | Status |
|-------|--------------|--------|
| Schema | The `harness.yaml` format, validation and security rules | Stable (v1) |
| Exchange | Send a fragment to another person as a signed offer | Accepted (v2) |
| Registry | Hosted search, integrity hashes, transparency log | In review (v2) |

You do not need harness-kit to conform. Any tool that validates and applies `harness.yaml` as the spec describes is conformant.

## Contribute

Changes to behavior go through a [proposal](https://github.com/harnessprotocol/harness-protocol/blob/main/CONTRIBUTING.md). Typos can go straight to a pull request. Report vulnerabilities as described in the [security policy](https://github.com/harnessprotocol/harness-protocol/blob/main/SECURITY.md).
