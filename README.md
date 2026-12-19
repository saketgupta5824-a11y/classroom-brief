# Classroom Brief Community

A free, read-only Google Classroom plugin for Codex. It helps students find their classes, assignments, deadlines, personal submission status, announcements and available attachment links.

## Release status

**Public beta package (v0.1.0-beta.1).** Anyone can download the package. The maintainer-hosted Community service currently requires an invitation and Google OAuth test-user access. Local Codex installation was previously verified; complete sign-in and reading from a separate student account still need verification. The hosted service may not yet return all attachment links. A public ChatGPT plugin directory listing is a separate release step.

## Install in Codex

Download and extract this repository using GitHub's **Code → Download ZIP**, or clone it. In a terminal, from the extracted repository directory, run:

```sh
codex plugin marketplace add .
codex plugin add classroom-brief@classroom-brief-beta
```

Select Classroom Brief in a new Codex conversation and ask, “What's due in my classes this week?” A Codex version with plugin and remote MCP support is required.

### Connect your own Classroom

1. Request access to the Community beta from the maintainer. While Google OAuth is in Testing mode, your own Google account must also be listed as a test user.
2. Open [Classroom Brief Community](https://classroom-brief-community.plumhill10.chatgpt.site) using your invited ChatGPT account.
3. Connect your own Google Classroom account and review Google's read permissions. Your school may restrict third-party connections.
4. Confirm you can see only your own courses and coursework. Check assignment dates and attachment links against Google Classroom.

Never send passwords, verification codes, OAuth secrets, or tokens to the maintainer. If access is denied, use the repository's Issues page to report the problem without including private classroom content.

## What is included

- `.agents/plugins/marketplace.json`: Codex marketplace manifest.
- `plugins/classroom-brief/`: plugin manifest, MCP connection and classroom-reading skill.
- `server/`: separate source for the Community service, including fictional test fixtures and instructions for deploying your own copy with your own Google Cloud credentials. See [server setup](server/README.md). A self-hosted instance requires adapting the plugin's MCP URL and sign-in instructions to the new instance and completing the host's authentication setup.

## Privacy and permissions

Classroom Brief is designed to read a connected student's published coursework and their own submissions. It does not submit assignments or modify a classroom. It does not request broad Google Drive access. Attachments are links and remain subject to Google's access controls.

The Community server is designed to isolate users by authenticated Site identity, encrypt saved Google refresh tokens and retrieve coursework on request. Disconnect removes saved connection data. Cross-account operation must still be confirmed during beta testing.

Classroom Brief Community is independent of any university or school. It is not an official Google or university product.
