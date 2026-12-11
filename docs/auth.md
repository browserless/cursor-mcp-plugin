# Authentication

The Browserless MCP server supports two authentication methods. The plugin uses **OAuth**; the API token remains available for manual installs and scripts.

## OAuth (plugin install)

The plugin declares no credentials at all:

```json
{
  "mcpServers": {
    "browserless": {
      "type": "http",
      "url": "https://mcp.browserless.io/mcp"
    }
  }
}
```

Send JSON-RPC requests to `https://mcp.browserless.io/mcp`. An unauthenticated `POST` to `/mcp` returns HTTP 401 and advertises `https://mcp.browserless.io/.well-known/oauth-protected-resource/mcp` in the `resource_metadata` parameter.

Use either of these protected-resource documents. Both return 200 with the same body (`resource` `https://mcp.browserless.io/mcp`, authorization server `https://mcp.browserless.io`, scope `email`):

- `https://mcp.browserless.io/.well-known/oauth-protected-resource`
- `https://mcp.browserless.io/.well-known/oauth-protected-resource/mcp`

Authorization-server metadata is `https://mcp.browserless.io/.well-known/oauth-authorization-server`. Registration, authorize, and token URLs are `/oauth/register`, `/oauth/authorize`, and `/oauth/token` on that same host. The copies nested under `/mcp` return 404.

If a client tries the older `/mcp/.well-known/oauth-protected-resource` path, it will receive HTTP 404. Use one of the two well-known paths above. To verify discovery without using a token, run:

```bash
node scripts/verify-mcp.mjs --discover
```

Cursor registers itself from that metadata and shows an **Authenticate** button. Clicking it opens the Browserless consent screen; approve, and Cursor stores the resulting tokens itself.

**No token is ever committed to this repository, pasted into a config file, or written to disk in plaintext.** Tokens refresh automatically and can be revoked from your Browserless account.

Re-authenticate at any time from **Settings → Plugins → Browserless**.

## API token (manual install)

If you configure the server by hand rather than installing the plugin, authenticate with a Bearer token:

```json
{
  "mcpServers": {
    "browserless": {
      "type": "http",
      "url": "https://mcp.browserless.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_BROWSERLESS_TOKEN"
      }
    }
  }
}
```

Generate a token at [account.browserless.io](https://account.browserless.io); sign up at [browserless.io/signup/email](https://www.browserless.io/signup/email). Note that the token sits in `mcp.json` in plaintext — prefer the plugin install if you would rather Cursor manage the credential.

The server also accepts `?token=` as a query parameter, which is convenient for scripts but exposes the token in URLs and logs.

## Rotating credentials

- **OAuth** — revoke the authorization in your Browserless account, then re-authenticate in Cursor.
- **API token** — generate a new token at [account.browserless.io](https://account.browserless.io), replace the value after `Bearer ` in `~/.cursor/mcp.json`, restart Cursor, then revoke the old token.
