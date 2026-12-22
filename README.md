# AI Quest Helper

Keep track of NPCs, quests and how they connect in a tabletop RPG campaign by asking in plain language. A local LLM running in Ollama reads your request, then searches, creates and links entries through an MCP server that stores everything in SQLite.

I built it to learn how an agent picks tools and chains several calls together, and how well a local model manages that.

## How it works

```
quest-agent        Ollama model + command-line chat
     │  stdio (MCP)
quest-mcp-server   11 tools on top of a SQLite database
     ├─ NPCs: create, look up, search by name or location, update disposition and notes
     ├─ Quests: create, look up, list, find by NPC name, set status
     └─ Relationships between any two entries (NPC ↔ quest, NPC ↔ NPC, ...)
```

For a request like "Han the Hunter at the tavern gives the party a quest to clear the wolf den", the agent first searches for Han. It creates Han if he doesn't exist yet, then creates the quest, links the two, and sums up what it did. It calls one tool at a time and looks at each result before choosing the next step.

`quest-cli-simple` is a small test client that calls the server's tools directly, without a model.

## Running it

You need Node.js 18+ and [Ollama](https://ollama.com).

```bash
# Pull the exact model the agent is configured for
ollama pull qwen2.5:32b-instruct-q4_K_M

# Build the server and the agent
cd quest-mcp-server && npm install && npm run build
cd ../quest-agent && npm install && npm run build

# Start the agent; it launches the server itself
npm start
```

Start the agent from inside `quest-agent`, because it finds the server at `../quest-mcp-server`. The database is created at `quest-mcp-server/data/quest.db` the first time it's used.

In the chat, `reset` clears the conversation history and `exit` quits.

## Models

Model, context size, iteration limit (default 10) and system prompt are set in `quest-agent/src/config.ts`.

| Model | Tool use | Speed | Notes |
|---|---|---|---|
| qwen2.5:32b | Excellent | Fast | Recommended. Handled all of my test cases |
| qwen3:30b | Poor | Fast | Often picked the wrong tool |
| llama3.3:70b | Good | Very slow | Too slow to be practical |

The 32B model wants about 32 GB of RAM and a GPU with 12 GB+ of VRAM. I tested on an AMD RX 7900 XT. Smaller models run, but they make worse decisions.

## Design choices

- One relationships table covers every pair of entry types, instead of a separate join table for each pair. Adding a new type needs no schema change, but the app has to check that types match because the database doesn't.
- NPC notes are a timestamped text log rather than an events table. The model can read it easily, but you can't query the history.
- The model runs locally in Ollama, so it costs nothing and your campaign data stays on your machine. In exchange, the reasoning is weaker than a hosted model like Claude or GPT-4.

## License

MIT
