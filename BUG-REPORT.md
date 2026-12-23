# Bug report draft: MEMORIA_URL is ambiguous in the quickstart

## Summary

The docs give the MCP endpoint as `https://www.memoriaagent.site/mcp`, then
the Claude Code and Python examples build the URL as `$MEMORIA_URL/mcp` and
`os.environ["MEMORIA_URL"] + "/mcp"`. A reader who sets `MEMORIA_URL` to the
endpoint the docs just gave them ends up calling
`https://www.memoriaagent.site/mcp/mcp`, which fails.

## Evidence

- Docs, Getting access: "The MCP endpoint your agents connect to:
  https://www.memoriaagent.site/mcp"
- Docs, Claude Code example: `memoria "$MEMORIA_URL/mcp"`
- Docs, Python example: `url = os.environ["MEMORIA_URL"] + "/mcp"`
- Neither example says MEMORIA_URL must be the bare host without `/mcp`.

## Fix

State once, where MEMORIA_URL is introduced:

> Set MEMORIA_URL to the bare address, without the path:
> MEMORIA_URL=https://www.memoriaagent.site
> The examples append /mcp themselves. If you paste the full endpoint,
> you will call /mcp/mcp and the connection will fail.

Or change the examples to use the full endpoint directly and drop the
append. Either fix removes the trap for first-time integrators.
