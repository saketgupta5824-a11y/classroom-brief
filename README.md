# Classroom Brief Community

A free, read-only Google Classroom plugin for Codex. See courses, assignments, deadlines, your own submission status, announcements and available attachment links.

## Download and install

1. [Download Classroom-Brief-GitHub-beta.zip](./Classroom-Brief-GitHub-beta.zip) (use the Download raw file button on the file page).
2. Extract the ZIP and open a terminal inside the extracted `Classroom-Brief` folder.
3. Run:

```sh
codex plugin marketplace add .
codex plugin add classroom-brief@classroom-brief-beta
```

4. Select Classroom Brief in Codex and ask what is due this week. A Codex version with plugin and remote MCP support is required.

## Beta access

Anyone can download the package, but the hosted Community service currently requires an invitation and Google OAuth test-user access. Request access from the maintainer, open [Classroom Brief Community](https://classroom-brief-community.plumhill10.chatgpt.site), then connect your own Google Classroom account. Never share passwords, verification codes or tokens. School administrators may restrict third-party apps.

Local Codex installation previously passed; a complete separate-student login and live read remain unverified. The hosted service may not yet return all attachment links. Public ChatGPT directory listing is a separate step.

## Source and privacy

The ZIP includes the Codex marketplace manifest, plugin files, and the Community server source with fictional test fixtures. For self-hosting instructions, see `server/README.md` inside the extracted package. The server is designed for per-user authenticated access, encrypted refresh tokens and on-demand coursework retrieval. Disconnect removes the saved connection. It does not submit assignments or modify classrooms, and does not request broad Drive access.

Classroom Brief is independent of any university or school and is not an official Google product. Report problems through Issues without sharing private classroom content.
