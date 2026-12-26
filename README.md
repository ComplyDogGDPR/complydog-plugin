# ComplyDog plugin

Connects your editor's agent to [ComplyDog](https://complydog.com), the compliance platform for GDPR, ISO 27001, SOC 2, NIS2, DORA and the EU AI Act.

It adds one remote MCP server, `https://api.complydog.com/mcp`. You sign in with your own ComplyDog account (OAuth) and choose which companies the agent can see. There are no API keys to copy.

## What you can ask

- "How ready are we for ISO 27001, and what's the next step?"
- "What needs my attention in ComplyDog this week?"
- "Which subprocessors do we list, and what does our Trust Center show?"
- "Which policies are due for review, and what's in our risk register?"
- "Draft answers for the security questionnaire from Acme using our answer library."
- "Add a note to our backups safeguard: restore tested today."

## What it can and can't do

- It reads frameworks, requirements, safeguards, proof, action items, connected-tool checks, policies, risks, subprocessors, security questionnaires and your Trust Center.
- If an admin turns on "Let AI apps add proof", it can add proof notes, links and page captures, and suggest guide steps are done. Everything it adds waits in **Review AI additions** until someone on your team checks it, and counts towards nothing until then.
- It can't mark anything as met, edit or delete records, or change your Trust Center.

Each call uses your own ComplyDog permissions. An admin can disconnect any app in **Settings → AI connections**. You need a ComplyDog account with AI connections turned on.

## Links

- Setup guide: https://complydog.com/mcp
- Help centre: https://support.complydog.com
- Privacy: https://complydog.com/privacy
- Terms: https://complydog.com/terms
- Also listed in the [Claude Connectors Directory](https://claude.ai/directory/complydog) and the official MCP Registry as `com.complydog/complydog`.

## Support

support@complydog.com
