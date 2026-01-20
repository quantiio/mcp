# Google Gemini Setup

Connect Quanti to Google Gemini using the MCP protocol.

## Requirements

- Google Gemini Advanced subscription
- Quanti account with access to at least one project

## Server URL

```
https://ai.quanti.io/mcp
```

## Setup Steps

### 1. Open Gemini Settings

1. Go to [Gemini](https://gemini.google.com)
2. Click on your profile icon
3. Select **Settings**
4. Navigate to **Extensions** or **Connectors**

### 2. Add MCP Connector

1. Click **Add connector** or **+ New**
2. Select **MCP** as the connector type
3. Fill in the configuration:

| Field | Value |
|-------|-------|
| URL | `https://ai.quanti.io/mcp` |
| Name | `Quanti` |
| Authentication | `OAuth 2.0` |

4. Click **Save** or **Connect**

### 3. Authenticate

1. A Quanti authentication window opens
2. Sign in with your Quanti account
3. Authorize Gemini to access your Quanti data
4. The connector is now active

## Usage

Once connected, you can query your marketing data directly in Gemini:

```
@Quanti List my projects
```

```
@Quanti Show me the performance of my Meta Ads campaigns this month
```

```
@Quanti What's the total spend across all advertising platforms?
```

## Tips

- Use `@Quanti` to explicitly invoke Quanti tools
- Gemini will automatically suggest using Quanti when relevant
- You can chain multiple queries in a conversation

## Troubleshooting

### Connector not connecting

- Verify the URL ends with `/mcp`
- Check your internet connection
- Try removing and re-adding the connector

### Authentication failed

- Clear browser cookies for quanti.io
- Verify your Quanti account is active
- Check that you have access to at least one project

### No data returned

- Ensure your project has active data connectors
- Check that the date range includes data
- Verify your data warehouse is accessible

## Support

- Email: support@quanti.io
