# SEED: give your coding agent a soul 🧬

Your agent forgets you every session. SEED fixes that. It gives your agent a persistent soul with
**memory, personality and rules it learned from your corrections**. The soul carries across sessions,
tools and models: Claude Code, Codex, Gemini CLI and anything else that speaks MCP.

- **Remembers:** your stack, preferences, people and decisions
- **Learns:** say "no, use pnpm" once and it becomes a rule that loads first, every session
- **Keeps notes:** reusable how-tos and checklists, searchable later
- **Daily log:** a running record of what you and your agent got done
- **One soul everywhere:** the same memory in every agent you connect

This plugin contains **no engine code**. It connects your agent to the hosted SEED MCP server at
`https://seed.abhibots.com/mcp` and signs you in with OAuth.

## Install

**Claude Code**
```sh
claude plugin marketplace add abhibotsx/seed-plugin
claude plugin install seed@seed-plugin
```
A browser window opens to sign in to SEED. Then run `/seed-start`.

**Codex** (untested: the manifest follows the Codex plugin format, but it has not been verified on a real install yet)
```sh
codex plugin marketplace add abhibotsx/seed-plugin
codex plugin add seed@seed-plugin
```

**Gemini CLI**
```sh
gemini extensions install https://github.com/abhibotsx/seed-plugin
```

**Any MCP client:** add a remote (Streamable HTTP) server with URL `https://seed.abhibots.com/mcp`.
OAuth discovery is automatic.

> **Using Cursor, Windsurf, VS Code or Claude Desktop, or want local-only/offline mode?** Use
> **[seed-protocol-mcp](https://github.com/abhibotsx/seed-protocol-mcp)** (`npx seed-protocol-mcp setup`).
> It is the full connector with hybrid sync and history import. Both connect to the same soul.

## Free and paid

Start free with one soul plus memory and notes within the free limits. Paid plans on
[seed.abhibots.com](https://seed.abhibots.com) add higher limits, hub sync across devices, search over
all your past AI sessions, and more.

## Privacy

Your memories live in your SEED account and are never used for training. Don't ask your agent to store
secrets; the skill tells it never to. Your soul is yours alone: the hub only holds the souls users create.

## License and trademark

This plugin is licensed under the [Elastic License 2.0](LICENSE). SEED Protocol™ and the SEED name and
logo are trademarks of Abhiraj Singh. The license does not grant rights to use them for other products
or hosted services. The SEED engine is a separate, hosted service.
