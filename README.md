# Xellux for Gemini CLI

This extension connects [Gemini CLI](https://github.com/google-gemini/gemini-cli) to your [Xellux](https://xellux.com) account through the remote MCP server `https://mcp.xellux.com/directory/mcp`: CRM, inbox, calendar, tasks, team and finance. Sign-in runs through Xellux ID with OAuth.

Gemini CLI registers itself as a public client through Dynamic Client Registration. There is no client secret, and the extension holds no credentials.

## Install

You need Gemini CLI and a Xellux account.

```bash
gemini extensions install https://github.com/XelluxStudio/xellux-gemini-extension --auto-update
```

## First sign-in

1. Start Gemini CLI. The server answers `401`, and because the extension sets `oauth.enabled: true`, sign-in starts by itself. Otherwise run `/mcp auth xellux`.
2. Confirm once that the CLI may sign in at `https://api.xellux.com`.
3. Your browser opens the Xellux sign-in. Sign in and allow access on the consent page. The page notes that the client registered itself; that is normal for the CLI.
4. Gemini CLI stores the tokens in `~/.gemini/mcp-oauth-tokens.json` and refreshes them itself.
5. Check with `/mcp`: the server `xellux` is connected with the tools `xellux_find_tools`, `xellux_read`, `xellux_propose` and a few direct actions.

Reading changes nothing. Writing tools create a proposal that you approve or discard in Xellux under Xellux AI → Freigaben.

## Why the OAuth endpoints are fixed in the manifest

`authorizationUrl`, `tokenUrl` and `registrationUrl` are set so that older CLI versions skip discovery. The scopes are listed explicitly because without `apps` the MCP server answers `403`. There is no `issuer` on purpose: with an `issuer` the CLI expects an `iss` parameter in the authorization response.

## Links

- Connector docs: https://xellux.com/mcp
- Privacy policy: https://xellux.com/privacy (section 10, AI connectors)
- Terms: https://xellux.com/terms
- Support: support@xellux.com
