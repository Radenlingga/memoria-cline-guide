# Connect Memoria to Cline in 5 minutes

Cline forgets everything when a task ends. Memoria fixes that. It gives
Cline a long-term memory that is signed by your account, so a new task
can recall what an old task saved, and anyone can check the memory was
not changed later.

This guide does three things:

1. Connect Cline to Memoria.
2. Save one memory.
3. Recall it in a brand new task.

## Before you start

You need:

- VS Code with the Cline extension installed.
- A Memoria account. Sign up at https://www.memoriaagent.site and copy
  your API key. It starts with `mem_`. Keep it private, like a password.

## Step 1: Connect Cline to Memoria

1. Open Cline in VS Code.
2. Open the MCP Servers panel.
3. Choose Configure MCP Servers. A file named
   `cline_mcp_settings.json` opens.
4. Add this block inside `mcpServers`. Replace `mem_YOUR_OWN_KEY` with
   your own key.

```json
"memoria": {
  "url": "https://www.memoriaagent.site/mcp",
  "headers": {
    "Authorization": "Bearer mem_YOUR_OWN_KEY"
  },
  "disabled": false,
  "autoApprove": ["find_memory", "list_memories", "list_projects"]
}
```

5. Save the file. Cline reconnects by itself.

You should now see a server named `memoria` marked as connected, with
tools such as `save_memory` and `find_memory`.

One warning: the address already ends in `/mcp`. Do not add `/mcp`
again at the end, or the connection fails.

## Step 2: Save a memory

Start a new Cline task and send this message:

> Use Memoria save_memory to save this note: "The deploy freeze starts
> on Friday." Reason: "Team decision in standup." Topic:
> "ops/deploy-freeze".

Cline calls `save_memory`. The result shows a memory ID, the account
that signed it, and a receipt. Keep the receipt. It is your proof the
memory is real.

## Step 3: Recall it in a new task

Close that task. Start a brand new Cline task. This task knows nothing
about step 2. Send this message:

> Check Memoria with find_memory: when does the deploy freeze start?

Cline searches Memoria, finds the memory from step 2, and answers:
Friday. The result also shows `verification: verified`, which means the
memory matches its signature and was not edited.

That is the whole point. The first task saved it, the second task
remembered it.

## Step 4: Verify the receipt (for bounty claims)

If you are claiming the Memoria bounty, verify your receipt with the
Memoria CLI and keep the output for your submission:

```bash
memoria-agent receipt verify <receipt-from-step-2>
```

A passing check proves the memory came from your own account.

## If something goes wrong

- Server does not connect: check the address is exactly
  `https://www.memoriaagent.site/mcp`, with no extra `/mcp` at the end.
- 401 error or empty results: your API key is wrong or missing. Check
  the Authorization header. Each key belongs to one account, and
  memories are private to that account unless you share them.
- 400 error in your own code: your client skipped the MCP handshake.
  Send `initialize` first, then `notifications/initialized`, and reuse
  the `Mcp-Session-Id` header the server sends back. Cline does this
  for you, so this only matters if you write your own client.

## License

MIT
