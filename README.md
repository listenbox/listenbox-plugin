# Listenbox

Manage your [Listenbox](https://listenbox.app) audio and video podcasts from
your AI agent. The plugin connects to the hosted Listenbox MCP server at
`https://mcp.listenbox.app/mcp`; there is nothing to install or run locally.

## Before you start

You need a Listenbox account. The first time the agent uses a Listenbox tool,
your browser opens the Listenbox dashboard. Sign in, review the requested
access, and approve the connection. Your Listenbox permissions still apply: a
viewer cannot edit, and only an owner can delete.

To disconnect, open
[MCP connections](https://web.listenbox.app/oauth/connections) and choose
**Disconnect**.

## What the agent can do

- List your teams, podcasts and episodes, with each episode's publication and
  processing state
- Create an audio or video podcast and edit its details, including the artist,
  website, explicit-content declaration and Apple Podcasts categories that
  podcast apps show
- Read and change the order of published episodes
- Invite collaborators to a team or a podcast, change their roles and remove
  them
- Import a podcast from its RSS feed and check the import's progress
- Upload a recording of any size as a new episode: the agent's own code sends
  the file to a pre-signed upload URL, with no browser and never through the
  conversation
- Delete an episode or a podcast, after you confirm, and check the deletion's
  progress

YouTube channel synchronization runs in the Listenbox desktop app or
[CLI](https://listenbox.app/guides/publish-with-the-cli/), not in this plugin.

## Try it

- List my Listenbox podcasts and their latest episodes
- Create a new video podcast in Listenbox called Weekly Demos
- Upload interview.mp3 as a draft episode of my podcast

## Links

- [Setup guide](https://listenbox.app/guides/connect-an-mcp-client/)
- [Help](https://listenbox.app/help/)
- [Privacy policy](https://listenbox.app/privacy/)
- [Terms of service](https://listenbox.app/terms/)
- Support: [hello@listenbox.app](mailto:hello@listenbox.app)

## Package layout

This repository is one plugin in two manifest formats:

- `plugin.json` and `mcp.json`: the
  [Agent Plugins](https://agent-plugins.org) format used by ChatGPT and Codex
- `.antigravity-plugin/plugin.json` and `mcp_config.json`: Google Antigravity

Install it in Antigravity with:

```sh
agy plugin install https://github.com/listenbox/listenbox-plugin
```

## Changing the server's tools

Claude, ChatGPT and Antigravity read tool descriptions and annotations from
the live server, so a server deploy needs no plugin release. Tool names are
the exception: the Claude directory listing captured them in
`listed-tools.txt`, and the ChatGPT review cases in `plugin.json` name some of
them. The `check-live` Moon task compares both with the live server after
every deploy and names the listing edit or ZIP upload a rename needs.
