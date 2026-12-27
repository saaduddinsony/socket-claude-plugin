# Privacy: Socket BaaS plugin for Claude

This page describes what the Socket BaaS plugin for Claude does with data, and what moves
when you connect Claude to your Socket server, with the plugin or without it. It covers
nothing else. Your Socket server is yours: what it stores and who can reach it is
decided by whoever runs it.

## What the plugin is

Three skills written in Markdown and one connector entry whose address you fill in. It
contains no program, hook or script, and it does not run anything on your computer.

## What data moves, and where

- **Between Claude and your Socket server.** When you connect a project, Claude sends
  tool calls to the address you entered, with the access token you entered or the one your
  server handed out when you signed in. Tool calls
  can read your database's structure and rows, and can change them if you allowed
  writing. The answers return to your conversation with Claude.
- **To Supabase's public documentation.** The connector's documentation search tool,
  where your server offers it, sends the search words to `supabase.com`. It sends
  nothing from your database.
- **To the plugin's authors: nothing.** The plugin has no telemetry, no analytics and no
  account. We do not receive your address, your token, your prompts or your data.

## Where your settings are kept

- In Claude Code, the address is saved in your Claude Code settings and the access token
  in Claude Code's credential store, on your computer.
- In the Claude apps, a custom connector's address is stored by Anthropic for your account,
  together with the access token you entered or, if you signed in with Socket, the tokens
  your server handed out. Your dashboard password goes to your own server only; neither
  Claude nor the plugin sees it.

## Anthropic

Your conversations with Claude, including what the connector returns into them, are
handled by Anthropic under the terms and privacy policy of your Claude plan.

## How to stop

Remove the plugin or the connector in Claude. Then open your Socket dashboard, Account,
Access Tokens: delete the access token, or choose Disconnect next to Claude under Connected
apps if you signed in. Either one stops working at once.

## Contact

Open an issue at https://github.com/saaduddinsony/socket-claude-plugin/issues. Please do not put
secrets or personal data in an issue.
