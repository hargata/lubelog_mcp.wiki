# Local Auth

Configure the MCP server with local auth if you want to have a single set of credentials shared amongst all users. This means that there is a set of credentials set within the environment variables when the MCP server is initialized and all the tools within this MCP server will utilize the same set of credentials when interacting with your LubeLogger instance. This configuration provides convenience in setting up across multiple devices and users, it is also the only configuration where the landing/status page will function correctly.

## Security Concern

If authentication is set at the local level, anyone who can find and reach your MCP server will have access to your LubeLogger instance. It is strongly recommended that this configuration is only used behind a VPN or LAN, do not expose this MCP server to the internet, and that you should only share access to this MCP server to users you trust. If this exceeds your risk tolerance, you should instead configure the MCP server with [Header Auth](https://github.com/hargata/lubelog_mcp/wiki/Header-Auth)

## Choosing Credentials

For maximum convenience, you will want credentials that can access all vehicles(current and future) in the LubeLogger instance, so that every user who is using the MCP server can access their vehicles, which means more likely than not you will be using the Root User credentials. However, be advised that this does open up the possibility of someone accessing a vehicle they don't have access to if they were to login directly to the LubeLogger instance using their own credentials.

## Installation and Configuration

1. Clone [docker-compose.yml](https://github.com/hargata/lubelog_mcp/blob/main/docker-compose.yml) file
2. Uncomment and fill in the environment variables `LUBELOG_INSTANCE`, `LUBELOG_USER`, and `LUBELOG_PASS`
3. Run `docker compose up`
4. Configure your AI Agent based on this sample Claude config:
```
{
  "mcpServers": {
    "lubelogger": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://localhost:40150/api/mcp"
      ]
    }
  }
}
```
Note that `40150` is just the default port as specified in `docker-compose.yml` if you changed the port you'll need to change it in the Claude config.

5. Optional: Navigate to `http://localhost:40150` for the status page to check if the MCP server is able to connect to your LubeLogger instance.
6. Restart your AI Agent and verify that the LubeLogger MCP server is connected.