# Classroom Brief Community

A free, read-only Google Classroom plugin for Codex. See courses, assignments, deadlines, your own submission status, announcements and available attachment links.

## Set up with ChatGPT

Copy this repository's GitHub URL into ChatGPT, together with this prompt:

> Download and inspect this Classroom Brief repository. Follow its setup instructions, install the Classroom Brief plugin if my environment supports it, and complete the preparation for me. Let me know when I need to sign in to Google or approve access. Then verify my own Classroom connection.

ChatGPT can prepare the repository and perform supported installation steps when it has access to the necessary software and tools. You must complete your own Google sign-in and consent. A GitHub link alone does not install a ChatGPT web plugin or grant access to private Classroom data.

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

The Community Site is public and the Google OAuth app is in production. Google verification and any unverified-app limit may still apply; school administrators may restrict third-party access. Local Codex installation previously passed; a complete separate-student login and live Classroom read remain unverified. The hosted service may not yet return all attachment links. Public ChatGPT directory listing is separate. The original [beta release](https://github.com/saketgupta5824-a11y/classroom-brief/releases/tag/v0.1.0-beta.1) contains the full server source and fictional test fixtures; its archived invitation instructions predate the public sign-in change.

## Privacy

The Community service is designed for per-user authenticated access and read-only retrieval. It does not submit assignments or modify classrooms, and does not request broad Drive access. Disconnect removes the saved connection. Read the [privacy policy](https://saketgupta5824-a11y.github.io/classroom-brief/privacy.html) and [terms](https://saketgupta5824-a11y.github.io/classroom-brief/terms.html).

Classroom Brief is independent of any university or school and is not an official Google product. Report problems through Issues without sharing private classroom content, credentials, or verification codes.
