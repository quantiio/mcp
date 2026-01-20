# Microsoft Copilot Setup

Connect Quanti to Microsoft Copilot Studio using the MCP protocol.

## Requirements

- Access to Microsoft Copilot Studio (Power Platform license)
- Quanti account with access to at least one project

## Server URL

```
https://ai.quanti.io/mcp
```

## Setup Steps

### 1. Create an Agent

1. Go to [Copilot Studio](https://copilotstudio.microsoft.com)
2. Click **+ Create** > **New agent**
3. Configure the agent:
   - **Name**: `Quanti Assistant`
   - **Description**: Assistant for marketing data analysis

### 2. Add MCP Server

1. In your agent, go to **Tools**
2. Click **Add a tool**
3. Click **New tool**
4. Select **Model Context Protocol (MCP)**
5. Fill in the fields:

| Field | Value |
|-------|-------|
| Server URL | `https://ai.quanti.io/mcp` |
| Authentication | `OAuth 2.0` |
| Type | `Dynamic discovery` |

6. Click **Create**

### 3. Authenticate

1. Click **Connect**
2. A Quanti login window opens
3. Sign in with your Quanti account
4. Authorize access
5. Click **Add and configure**

Quanti tools will appear automatically in the tools list.

### 4. Test the Agent

1. Use the **Test** panel on the right
2. Try questions like:
   - "What projects do I have access to?"
   - "Show me Google Ads campaigns from last month"

### 5. Publish the Agent

1. Click **Publish** (top right)
2. Choose deployment channels (Teams, Web, etc.)

## Deployment Options

### Microsoft Teams

1. Go to **Channels** > **Microsoft Teams**
2. Click **Enable Teams**
3. Share with users/teams

### Website

1. Go to **Channels** > **Custom website**
2. Copy the embed `<iframe>` code

## Troubleshooting

### Tools don't appear

- Verify the URL ends with `/mcp`
- Check OAuth authentication
- Delete and recreate the connector

### Authentication error

- Verify your Quanti account has access to at least one project
- Try in a private/incognito window

### Agent can't find data

- Check that your project has active connectors with data

## Support

- Email: support@quanti.io
