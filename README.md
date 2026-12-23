# Listenbox

Put your YouTube channel or playlist on Apple Podcasts and Spotify, from your
AI agent, and manage your [Listenbox](https://listenbox.app) podcasts there.
The plugin connects to the hosted Listenbox MCP server at
`https://mcp.listenbox.app/mcp`; there is nothing to install or run locally for
the plugin itself.

## Before you start

You need a Listenbox account. The first time the agent uses a Listenbox tool,
your browser opens the Listenbox dashboard. Sign in, review the requested
access, and approve the connection. Your Listenbox permissions still apply: a
viewer cannot edit, and only an owner can delete.

To disconnect, open
[MCP connections](https://web.listenbox.app/oauth/connections) and choose
**Disconnect**.

## From YouTube to a podcast

1. Give the link or @handle of a public channel or playlist. The agent shows it
   as a podcast: its name, picture, number of videos and first episodes
2. Say yes. The agent creates the podcast in your Listenbox team with the name,
   description and picture from YouTube
3. Install the [Listenbox app](https://listenbox.app/download/) on an Apple
   Silicon Mac or a Windows 11 PC and sign in. It brings the videos over and,
   while it runs, adds each new one. Your team's plan has to cover this
4. Ask how it is going. Once an episode is public, the agent gives you the RSS
   feed address and the steps to submit it once to Apple Podcasts and to Spotify

Videos never pass through the conversation. The
[CLI](https://listenbox.app/guides/publish-with-the-cli/) can bring them over
too.

## What else the agent can do

- List your teams, podcasts and episodes, with each episode's publication and
  processing state
- Read a podcast's analytics: downloads, listeners, top episodes, countries and
  listening apps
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

## Try it

- Put my YouTube channel on Apple Podcasts and Spotify
- Turn our sermon playlist into a podcast and add every new video automatically
- How is my podcast coming along? Are the episodes in yet?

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
every deploy and names the listing edit or ZIP upload a rename needs. A new
tool works before the Claude listing names it, so the task only reminds you.
