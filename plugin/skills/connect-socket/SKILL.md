---
name: connect-socket
description: Use when the user wants to connect Claude to their Socket server, when Socket's tools are missing from the conversation, or when the connection answers with an error such as 401, 403, 404 or 503. Covers Claude Code, the Claude apps on the web, desktop and phone, signing in with Socket, access tokens, and switching between read only and writing.
---

# Connect Claude to a Socket server

A Socket server belongs to the user, so there is no shared address. Everything comes from
the user's own Socket dashboard. This describes Socket 0.11.0 and later; the version is
under Organization settings, Updates.

1. **The MCP address of the project.** In the dashboard, open the project, choose
   **Connect**, then **MCP**. It is `https://<server>/mcp` for the first project and
   `https://<server>/projects/<ID>/mcp` for any other.
2. **A way in.** One of these:
   - **Signing in with Socket**, for the Claude apps. Claude opens the user's dashboard,
     they sign in there and allow the connection. There is no key to copy. The server needs
     HTTPS.
   - **An access token**, for this plugin in Claude Code, and for the apps if the user
     prefers one. In the dashboard, open **Account**, then **Access Tokens**, and create
     one. Read only is the default level and enough to start. A token can be limited to
     chosen projects. It starts with `sbp_` and is shown once.

Never ask the user to paste the token into the conversation, and never write it into a
file of their project. They type it into the field that asks for it. If a token does show
up in the conversation, do not repeat it, and suggest deleting it in the dashboard and
creating a new one.

## In Claude Code

The plugin asks for both values when it is switched on, and keeps the token in Claude
Code's credential store. To enter or change them later, run `/plugin`, choose this plugin
and open its options. `/mcp` shows whether the `socket` server is connected.

One plugin connects one project. For a second project, or to sign in instead of using a
token, the user adds the address by hand, then runs `/mcp`, picks the new server and
chooses to authenticate. The dashboard opens in the browser:

```bash
claude mcp add --transport http socket-shop "https://<server>/projects/<ID>/mcp"
```

## In the Claude apps (web, desktop, phone)

The Claude apps do not ask for a plugin's settings, so there the plugin brings the
skills and the user adds the server once as a custom connector. A connector added on the
web is also there in the desktop and phone apps.

Build this link with the user's MCP address, percent-encoded, and give it to them:

```text
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Socket&connectorUrl=<encoded MCP address>
```

In the dialog that opens they check the address and keep the sign-in choice that Claude
marks **Detected** (it may be called **OAuth** or **Sign in now**). After **Add** and
**Connect**, their own Socket dashboard opens. They sign in as always, and a page asks
whether to let Claude in. Tell them what to look at there before they press Allow: the app
is Claude and marked "Recognised", they go back to `claude.ai`, and the project is the
right one. Never ask for their dashboard password.

**With an access token instead**: in the same dialog they choose **API key** and enter the
token. Where the dialog asks which header to send it in, either of these works:
`Authorization` with the `Bearer` prefix, or `x-api-key` with the token alone. If the
dialog has no **API key** choice, they add a request header named `Authorization` with the
value `Bearer <access token>`.

Claude's servers make the connection, so the Socket server must be reachable from the
internet over HTTPS on port 443. A server on a home network or behind a VPN works with
Claude Code on the same network, but not with the Claude apps.

On a Team or Enterprise plan an Owner adds the connector for the organization. Signing in
then asks each member for the Socket dashboard login. If members should not have that, the
Owner enters an access token and everyone shares it: suggest a read-only token limited to
the projects the team works on.

## Read only, or allowed to write

The server only reads unless both are true: the address ends in `?read_only=false`, and
writing was allowed. With a token that means a level that may write. With signing in it
means the user chose "Read and write" on the page that asked. Someone who signed in and
chose "Read only" gets no error, the connection just keeps reading: to change it, they
disconnect, connect again and choose "Read and write". Keep the read-only address as the
everyday one. When the user asks for a change to the database, say what will change
and let them decide to switch.

## When it does not connect

| Answer | Meaning | What to do |
| --- | --- | --- |
| 401, using a token | No token, a wrong one, or one that was deleted | Create a new token and enter it again |
| 401 after signing in, or Claude asks to reconnect | The connection ended: 30 days without use, a changed dashboard password, or Disconnect in the dashboard | Connect again and sign in |
| Claude never offers to sign in | The server is older than 0.11.0, or `API_EXTERNAL_URL` in its `.env` does not start with `https://` | Update Socket or set the address, or use an access token |
| 403 with "read only" | The address asks to write, the token may not | Remove `?read_only=false`, or use a token that may write |
| 403 otherwise | The token may not read this project's database | Use a token with at least the read-only level |
| 404 on `/projects/<ID>/mcp` | Wrong project ID, a token limited to other projects, or a Socket version from before projects had their own MCP address | Check the ID in the dashboard and the token's projects, then update Socket |
| 503 | The project is paused | Resume it in the dashboard |
| No answer at all | The server cannot be reached from where Claude runs | Check the address, HTTPS and the firewall |

To end a connection, the user opens **Account**, then **Access Tokens**: tokens can be
deleted there, and **Connected apps** lists every app that signed in, with a Disconnect
button.

To check the address without Claude, the user can run this in a terminal. `401` means the
server is there and wants a token or a sign-in:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST "https://<server>/mcp"
```
