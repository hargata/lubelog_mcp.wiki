# Scope and Purpose

This is a research tool designed to explore the AI-enabled features for LubeLogger. It is intentionally designed to be de-coupled from the main LubeLogger application and needs to be deployed separately. This is not an oversight and the features in the MCP server will never be integrated directly within LubeLogger(i.e.: LubeLogger will never implement a MCP endpoint within the app itself).

This app is provided as-is with no support, as there is no way we can potentially re-create your exact environment and LLM models are ever-changing. We will not spin up a LLM model just to test your use-case, any issues that requires that for triage(i.e.: MCP Server won't integrate with `Name of AI Agent`) will be closed without explanation.

# Limitations

## Attachments in Records Created

MCP doesn't support file transfers, the only way we have found to work is to convert the file bytes to base64, transmit to the MCP server and reconstruct the file, but this adds significant overhead and AI agents can sometimes hallucinate the base64 encoding, hence why it is better for us to not implement attachments. You can prompt the AI Agent to extract information from an image and create a record from said information, but the uploaded file will not be added as an attachment to the record.