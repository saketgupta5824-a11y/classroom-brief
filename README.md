# Classroom Brief Community

A free, read-only Google Classroom plugin for Codex. See courses, assignments, deadlines, your own submission status, announcements and available attachment links.

## Install and connect

1. Download this repository with **Code → Download ZIP**, extract it and open a terminal in the extracted directory. Alternatively, clone the repository.
2. Run:

```sh
codex plugin marketplace add .
codex plugin add classroom-brief@classroom-brief-beta
```

3. Open [Classroom Brief Community](https://classroom-brief-community.plumhill10.chatgpt.site) and connect your own Google Classroom account. **No maintainer invitation or Google test-user registration is required.**
4. Select Classroom Brief in Codex and ask what is due this week. A Codex version with plugin and remote MCP support is required.

## Current status

The Community Site is public and the Google OAuth app is in production. Google verification and any unverified-app limit may still apply; school administrators may restrict third-party access. Local Codex installation previously passed; a complete separate-student login and live Classroom read remain unverified. The hosted service may not yet return all attachment links. Public ChatGPT directory listing is separate.

The original [beta release](https://github.com/saketgupta5824-a11y/classroom-brief/releases/tag/v0.1.0-beta.1) contains the full server source and fictional test fixtures; its archived invitation instructions predate the public sign-in change.

## Privacy

The Community service is designed for per-user authenticated access and read-only retrieval. It does not submit assignments or modify classrooms, and does not request broad Drive access. Disconnect removes the saved connection. Read the [privacy policy](https://saketgupta5824-a11y.github.io/classroom-brief/privacy.html) and [terms](https://saketgupta5824-a11y.github.io/classroom-brief/terms.html).

Classroom Brief is independent of any university or school and is not an official Google product. Report problems through Issues without sharing private classroom content, credentials, or verification codes.
