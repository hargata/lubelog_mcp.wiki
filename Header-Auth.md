# Header Auth

Configure the MCP server with header auth so that each user can only access the vehicle that their credentials have access to. For this configuration, the credentials are set at the AI Agent and is passed in to the MCP server every time it is called by the AI Agent. This is a much more secure implementation compared to [Local Auth](https://github.com/hargata/lubelog_mcp/wiki/Local-Auth) where every user shares the same set of credentials.

## Limitations

Because there isn't a pre-defined set of credentials, the landing/status page will not function when configured this way. The only way to check is to prompt your AI Agent for status of LubeLogger which will provide the credentials for the MCP server to check its connection to your LubeLogger instance.

This configuration also requires every user wishing to connect to the MCP server to provide their own credentials, which increases complexity

## Installation and Configuration

### API Key Auth(Recommended)

1. Clone [docker-compose.yml](https://github.com/hargata/lubelog_mcp/blob/main/docker-compose.yml) file
2. Uncomment and fill in the environment variable `LUBELOG_INSTANCE`
3. Generate an API Key following [these instructions](https://docs.lubelogger.com/Advanced/API#generating-api-keys)
4. Run `docker compose up`
5. Configure your AI Agent based on this sample Claude config:
```
{
  "mcpServers": {
    "lubelogger": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://localhost:5105/api/mcp?apiKey=<your-api-key>"
      ]
    }
  }
}
```
Note that `40150` is just the default port as specified in `docker-compose.yml` if you changed the port you'll need to change it in the Claude config.

Replace `<your-api-key>` with the token you generated in step 3.

6. Restart your AI Agent and verify that the LubeLogger MCP server is connected.

### Basic Auth

1. Clone [docker-compose.yml](https://github.com/hargata/lubelog_mcp/blob/main/docker-compose.yml) file
2. Uncomment and fill in the environment variable `LUBELOG_INSTANCE`
3. Generate a base64 encoded string of your user credentials in the following format `username:password`

Example: username test and password 1234 will result in `dGVzdDoxMjM0`

4. Run `docker compose up`
5. Configure your AI Agent based on this sample Claude config:
```
{
  "mcpServers": {
    "lubelogger": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "http://localhost:5105/api/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Basic <auth-token>" 
      }
    }
  }
}
```
Note that `40150` is just the default port as specified in `docker-compose.yml` if you changed the port you'll need to change it in the Claude config.

Replace `<auth-token>` with the base64 encoded string your user credentials generated in step 3.

6. Restart your AI Agent and verify that the LubeLogger MCP server is connected.