# CLIPZO

52 video styles for Shorts, Reels and TikTok. Ask your AI agent for a video, and CLIPZO's styles write, animate, voice
and render it on your own computer: app launches, explainers, story cartoons, trailers, charts, festive greetings and
more.

This repository connects CLIPZO to your agent. The styles themselves come with a CLIPZO pack from
[clipzo.studio](https://clipzo.studio).

## Claude Code

```
/plugin marketplace add 3am-si/clipzo-plugin
/plugin install clipzo@clipzo
```

Then ask: "make an App Launch reel about my app". The first time, sign in with the e-mail you bought CLIPZO with.
Claude installs the styles (about 500 MB) into `~/CLIPZO` and gets going.

## Gemini CLI

```
gemini extensions install https://github.com/3am-si/clipzo-plugin
```

## Any other agent

Buy a pack at [clipzo.studio](https://clipzo.studio), open your dashboard at
[app.clipzo.studio](https://app.clipzo.studio), copy the setup prompt for your agent and paste it in. The agent connects
CLIPZO and installs every style by itself.

CLIPZO's MCP server is `https://app.clipzo.studio/mcp`. It signs in with OAuth, or takes your `CLIPZO_TOKEN` as a Bearer
header. It's listed in the [MCP Registry](https://registry.modelcontextprotocol.io) as `studio.clipzo/clipzo`.

## What's here

- `.claude-plugin/`: the Claude Code plugin and marketplace manifests
- `.mcp.json`: the CLIPZO MCP server
- `skills/clipzo/`: tells your agent where the styles are and how to pick one
- `gemini-extension.json` and `GEMINI.md`: the same for Gemini CLI

## Licence

The files in this repository (the manifests, connector configuration and skill pointer) are MIT licensed; see
[LICENSE](LICENSE). The CLIPZO styles and the CLIPZO service are sold separately under the
[CLIPZO Terms](https://clipzo.studio/terms/).

Support: support@clipzo.studio · [Terms](https://clipzo.studio/terms/) · [Privacy](https://clipzo.studio/privacy/)
