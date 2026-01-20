# ChatGPT Setup

Connect Quanti to ChatGPT using the MCP protocol.

## Requirements

- ChatGPT Plus or Team subscription
- Quanti account with access to at least one project

## Server URL

```
https://ai.quanti.io/mcp
```

## Setup Steps

### 1. Open Settings

1. Go to [ChatGPT](https://chatgpt.com)
2. Click on your profile (bottom left)
3. Click **Settings**
4. Navigate to **Apps** or **Connectors**

### 2. Add MCP Server

1. Click **Add an app** or **+ Connector**
2. Select **MCP** as the type
3. Fill in the fields:

| Field | Value |
|-------|-------|
| URL | `https://ai.quanti.io/mcp` |
| Name | `Quanti` |
| Authentication | `OAuth 2.0` with dynamic discovery |

4. Click **Connect**

### 3. Authenticate

1. A Quanti login window opens
2. Sign in with your Quanti account
3. Authorize access
4. The connector is now active

## Usage

Once connected, Quanti tools are automatically available in your conversations:

```
List my Quanti projects
```

```
Show me Google Ads campaign performance for last week
```

```
What are the top 10 keywords by conversions?
```

## Troubleshooting

### Connector won't connect

- Verify the URL ends with `/mcp`
- Check that the server is accessible

### Authentication error

- Delete the connector and recreate it
- Verify your Quanti account has access to at least one project

### Tools not working

- Refresh the page
- Check that the connector is enabled

## Support

- Email: support@quanti.io
