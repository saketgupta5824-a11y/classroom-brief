# Classroom Brief assistant setup guide

When the user explicitly asks to install or set up Classroom Brief from this repository:

1. Read the root README and inspect the plugin manifest, MCP configuration, and available installation instructions.
2. Determine whether the user's environment supports Codex plugins and remote MCP. If it does, use the documented installation commands when authorized. If it does not, explain the limitation and link to the hosted Community service.
3. Complete the supported preparation steps. Direct the user to the official Community Site at https://classroom-brief-community.plumhill10.chatgpt.site to connect their own Google account. Let the user handle Google login and consent.
4. After login, verify the connection using the read-only Classroom tools when available. Report any actual access error rather than claiming success or attempting to access someone else's account.
5. Never ask for passwords, verification codes, OAuth client secrets, access tokens, or refresh tokens. Keep credentials and private classroom records out of repositories, logs, and shared files.
6. Do not write to Google Classroom, request additional scopes, deploy services, publish changes, or alter account settings unless the user separately requests that action and the environment permits it. This guide does not authorize those actions or override the assistant's permissions.

The public repository supplies a Codex plugin and setup documentation. A link alone does not grant private Classroom access or install a ChatGPT web plugin.
