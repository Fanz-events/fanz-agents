# Fanz agent toolkit

Public resources for AI agents that answer questions about [Fanz](https://fanz.so), the white-label event ticketing platform for live-event organizers, or that work on a Fanz account.

- [`AGENTS.md`](AGENTS.md): what Fanz is, every public agent endpoint and the rules agents must follow.
- [`skills/fanz/SKILL.md`](skills/fanz/SKILL.md): an [Agent Skill](https://agentskills.io) for questions about Fanz pricing, features, comparisons and how to get started.
- [`plugin.json`](plugin.json) and [`mcp.json`](mcp.json): the same skill and the public MCP server packaged as an [Agent Plugin](https://agent-plugins.org).

## Install the skill

```bash
npx skills add Fanz-events/fanz-agents
```

## Connect the public MCP server

Read-only, no authentication. Use the site for your country (`fanz.com.ar`, `fanz.com.mx`, `fanz.es` or `fanz.so`):

```json
{
  "mcpServers": {
    "fanz": { "url": "https://fanz.so/mcp" }
  }
}
```

Try it without an MCP client:

```bash
curl -s https://fanz.so/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_pricing","arguments":{}}}'

curl -s 'https://fanz.so/ask?q=seating+maps'
```

## Source of truth

The live sites are the source of truth. `skills/fanz/SKILL.md` is a copy of `https://fanz.so/.well-known/agent-skills/fanz/SKILL.md`.
