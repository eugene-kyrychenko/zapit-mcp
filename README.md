# zapit: Ukrainian IT job market for AI agents

Ask Claude, ChatGPT, Cursor or any other MCP client about IT jobs in Ukraine: open vacancies, salaries by role, level, city and tech, which skills are in demand, what to learn next. Answers are computed from the zapit.work vacancy database (30,000+ Ukrainian IT vacancies a year, refreshed daily) and include links to the jobs.

This is a hosted remote server. There is nothing to install and no API key.

- Endpoint: `https://zapit.work/mcp` (Streamable HTTP)
- Sign-in: OAuth in the browser with a Google account
- Free: 3 questions a day
- Setup guide: https://zapit.work/en/agents

## Connect

**Claude Code**

```bash
claude mcp add --transport http zapit https://zapit.work/mcp
```

Then run `/mcp`, choose zapit and sign in.

Or install the plugin, which adds the server and a skill that teaches the agent how to ask:

```
/plugin marketplace add eugene-kyrychenko/zapit-mcp
/plugin install zapit@zapit
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/eugene-kyrychenko/zapit-mcp
```

Then run `/mcp auth zapit` and sign in.

**Cursor**, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zapit": { "url": "https://zapit.work/mcp" }
  }
}
```

**Claude, ChatGPT and other clients:** see the [setup guide](https://zapit.work/en/agents).

## Tool

`ask_zapit(question)`: one self-contained question of up to 2000 characters, in English or Ukrainian. The tool does not see the rest of the conversation, so put the role, level, stack and city into the question.

Examples:

- How many Senior Python jobs are open in Kyiv, and what is the median salary?
- Show remote Junior QA Automation jobs.
- I know Python and SQL. What should I learn next to open the most new jobs?

## Limits

Ukraine only. The server is read-only. Questions and answers are logged, see the [privacy policy](https://zapit.work/en/privacy).

Support: support@zapit.work

## Українською

zapit відповідає на питання про IT-ринок праці України: вакансії, зарплати, навички в попиті, що вчити далі. Адреса сервера: `https://zapit.work/mcp`, вхід через Google, безкоштовно 3 питання на день. Як підключити: https://zapit.work/agents
