# Mistral Le Chat Setup

Connect Quanti to Mistral Le Chat using the MCP protocol.

## Requirements

- Mistral Le Chat account (free or paid)
- Quanti account with access to at least one project

## Server URL

```
https://ai.quanti.io/mcp
```

## Setup Steps

### 1. Open Le Chat Settings

1. Go to [Le Chat](https://chat.mistral.ai)
2. Click on your profile icon (bottom left)
3. Select **Settings**
4. Navigate to **Connectors**

### 2. Add Custom MCP Connector

1. Scroll to **Custom Connectors** section
2. Click **Add connector**
3. Fill in the configuration:

| Field | Value |
|-------|-------|
| Name | `Quanti` |
| URL | `https://ai.quanti.io/mcp` |
| Authentication | `OAuth 2.0` |

4. Click **Save**

### 3. Authenticate

1. Click on the Quanti connector to enable it
2. A Quanti authentication window opens
3. Sign in with your Quanti account
4. Authorize Le Chat to access your Quanti data
5. Return to Le Chat

## Usage

Once connected, you can query your marketing data directly in Le Chat:

```
List my Quanti projects
```

```
Show me the performance of my Google Ads campaigns this month
```

```
What's the total spend across all advertising platforms?
```

## Tips

- Enable the Quanti connector before starting a conversation
- Le Chat will automatically use Quanti tools when relevant
- You can explicitly ask to use Quanti: "Use Quanti to..."

## Troubleshooting

### Connector not connecting

- Verify the URL is exactly `https://ai.quanti.io/mcp`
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
