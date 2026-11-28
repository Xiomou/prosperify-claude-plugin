# Prosperify for Claude

Prosperify is a multi-currency personal finance app by Xiom OÜ (https://prosperify.ai). This plugin connects Claude to your own Prosperify account, so you can ask about your numbers in plain language, and keep them up to date, without opening the app.

## What you can do

- **Money review**: your net worth per currency, your biggest assets and debts, recent income and spending, and progress towards your savings goals.
- **Quick add**: log income and expenses from a sentence, a list, a pasted bank line or a receipt photo. Claude shows you what it will save and waits for your yes.
- **Refresh values**: update what your assets are worth, your loan balances and how much you've saved towards a goal, from figures you give it, with a before → after table to confirm.
- **Budget check**: budget versus actual by category for a month or a year, and help creating or adjusting budgets.

## Requirements

- A Prosperify account. You sign in on Prosperify's own consent screen the first time Claude connects.
- Claude on any plan that supports connectors and plugins.

## How it works

The plugin contains four skills (Markdown instructions in `skills/`) and one remote MCP server: `https://mcp.prosperify.ai/mcp`, declared in `.mcp.json`. It runs no local code and no hooks, and it installs no packages.

The MCP server:
- signs you in with OAuth 2.1 on Prosperify's consent screen;
- can read your own assets, liabilities, income and expense entries, savings goals and budgets;
- can add and update those records, one at a time;
- cannot delete anything, move money, or reach anyone else's data;
- is rate-limited to 60 calls a minute per account.

You can disconnect at any time in Prosperify Settings → Connected apps.

Prosperify is an information tool, not a financial adviser. Nothing this plugin produces is investment, tax or legal advice.

## Privacy Policy

The plugin sends Prosperify only what each tool call needs: for example, the date range for a list, or the fields of an entry you've confirmed. Prosperify stores records you choose to add or update in your account, and keeps metadata logs of connector calls (time, tool, outcome) for security. Prosperify does not read your Claude conversations, memory or files. Full policy, including retention, third-party processors and contact details: https://prosperify.ai/privacy

## Support

support@prosperify.ai · https://prosperify.ai/blog/connect-your-ai-assistant

## License

MIT, see `LICENSE`. The license covers this plugin's files. The Prosperify service is governed by its own terms at https://prosperify.ai/terms.
