# whobuildsit

**Find who makes every part of your satellite.**

[whobuildsit.com](https://whobuildsit.com) compares 1,700+ satellite and rocket parts from 330+ makers around the world by mass, power, price and other published figures. It is free and needs no account.

## What you can do

| Task | Page |
| --- | --- |
| Compare every model of one kind of part in one table | [Reaction wheels](https://whobuildsit.com/category/reaction-wheel), [star trackers](https://whobuildsit.com/category/star-tracker), [antennas](https://whobuildsit.com/category/antennas), [all parts](https://whobuildsit.com/browse) |
| See what space hardware costs | [Published prices](https://whobuildsit.com/prices), [what a CubeSat costs](https://whobuildsit.com/guides/cubesat-cost), [CubeSat kits](https://whobuildsit.com/cubesat-kits) |
| Add up mass and power for a CubeSat | [CubeSat planner](https://whobuildsit.com/cubesat-planner) |
| Turn a CAD file or parts list into makers | [Match my design](https://whobuildsit.com/match). The file stays on your computer |
| Find a hobby rocket motor | [Rocket motor finder](https://whobuildsit.com/rocket-motors) |
| Follow open ISRO purchases | [ISRO tenders](https://whobuildsit.com/isro-tenders), with RSS and calendar |
| List your company, free | [List your company](https://whobuildsit.com/list) |

## Use it from an AI assistant (MCP)

A hosted, read-only [Model Context Protocol](https://modelcontextprotocol.io) server. No key, no account.

```
https://whobuildsit.com/mcp
```

Claude Code:

```bash
claude mcp add --transport http whobuildsit https://whobuildsit.com/mcp
```

Then ask, for example, "compare reaction wheels under 500 g by momentum". [All 12 tools and setup for other assistants](https://whobuildsit.com/ai).

[![whobuildsit MCP connector](https://glama.ai/mcp/connectors/com.whobuildsit/catalog/badges/score.svg)](https://glama.ai/mcp/connectors/com.whobuildsit/catalog)

You can browse the tools and try them in your browser on [Glama](https://glama.ai/mcp/connectors/com.whobuildsit/catalog). It is also in the official MCP Registry as `com.whobuildsit/catalog`.

## About the data

- Figures come from NASA's Small Spacecraft Technology report, makers' own websites and datasheets, and makers themselves. [Sources](https://whobuildsit.com/sources).
- **Confirmed** means the maker sent the data. Everything else is unverified, so check the datasheet before you design around a number.
- Figures that contradict each other are left out, and the page says so.
- Nobody can pay to rank higher.

Found a mistake? [Tell us](https://whobuildsit.com/contact). This repository is the project overview; the source code is not published here.

## Author

Goutham K M. [github.com/Googlegoutham](https://github.com/Googlegoutham)
