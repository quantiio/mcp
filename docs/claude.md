# Claude Desktop Setup

Connect Quanti to Claude Desktop using the MCP protocol.

## Requirements

- Claude Desktop application
- Quanti account with access to at least one project

## Server URL

```
https://ai.quanti.io/mcp
```

## Setup Steps

### 1. Locate Configuration File

The Claude Desktop configuration file is located at:

**macOS**:
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows**:
```
%APPDATA%\Claude\claude_desktop_config.json
```

### 2. Add MCP Server Configuration

Edit the configuration file and add the Quanti server:

```json
{
  "mcpServers": {
    "quanti": {
      "url": "https://ai.quanti.io/mcp",
      "transport": "http"
    }
  }
}
```

### 3. Restart Claude Desktop

1. Quit Claude Desktop completely
2. Reopen Claude Desktop
3. The Quanti server will connect automatically

### 4. Authenticate

1. When you first use a Quanti tool, an authentication window will open
2. Sign in with your Quanti account
3. Authorize access
4. Return to Claude Desktop

## Usage

Once connected, you can ask Claude to use Quanti tools:

```
Use Quanti to list my projects
```

```
Query my marketing data to show Google Ads performance this month
```

```
What are the top performing campaigns across all platforms?
```

## Verifying Connection

To check if Quanti is connected:

1. Click the MCP icon in Claude Desktop
2. Look for "Quanti" in the list of connected servers
3. The status should show as "Connected"

## Troubleshooting

### Server not appearing

- Check the configuration file syntax (valid JSON)
- Verify the URL is correct
- Restart Claude Desktop

### Authentication issues

- Clear cached credentials and re-authenticate
- Verify your Quanti account has project access

### Tools not working

- Check the MCP server status in Claude Desktop
- Try disconnecting and reconnecting

## Support

- Email: support@quanti.io
