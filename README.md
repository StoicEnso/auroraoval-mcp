# AuroraOval MCP server

[![AuroraOval MCP connector](https://glama.ai/mcp/connectors/com.auroraoval/aurora-radar/badges/score.svg)](https://glama.ai/mcp/connectors/com.auroraoval/aurora-radar)

Check real-time Northern Lights (Aurora Borealis) and Southern Lights (Aurora Australis) visibility from any AI assistant or agent.

AuroraOval combines live 1-minute L1 spacecraft solar wind (`NOAA SOLAR1` / `DSCOVR` / `ACE`: `Bz`, `Bt`, proton speed, density, L1 transit ETA), OVATION Prime auroral reach, post-nautical `< -12°` astronomical darkness, moon illumination, and local hourly cloud-cover layers (Open-Meteo + MET Norway Locationforecast 2.0) into one clear `0-100` Tonight Viewing Score.

- **Endpoint (Streamable HTTP):** `https://auroraoval.com/mcp`
- **Auth:** none. Free read-only access (60 req/min/IP).
- **Registry ID:** `com.auroraoval/aurora-radar`
- **Docs:** https://auroraoval.com/docs · **API (OpenAPI 3.1):** https://auroraoval.com/openapi.json · **Agent Skill:** https://auroraoval.com/skill.md
- **MCP Server Card (SEP-1649):** https://auroraoval.com/.well-known/mcp/server-card.json
- **Google A2A Agent Card:** https://auroraoval.com/.well-known/agent.json (alias: https://auroraoval.com/.well-known/agent-card.json)

## Connect

Claude (Settings -> Connectors -> Add custom connector), ChatGPT, Cursor, VS Code, and any MCP client supporting Streamable HTTP (`2025-03-26`): add a remote server with the URL `https://auroraoval.com/mcp`.

```json
{
  "mcpServers": {
    "auroraoval": {
      "type": "http",
      "url": "https://auroraoval.com/mcp"
    }
  }
}
```

## Tools (4, all read-only)

| Tool | What it does |
| :--- | :--- |
| `check_aurora_tonight` | Tonight Viewing Score (`0-100`), verdict (`GO NOW` / `WATCH HORIZON` / `CLOUDY` / `LOW ACTIVITY`), hourly low/mid/high cloud cover, `< -12°` darkness window, moon phase, OVATION reach, and live L1 solar wind for any city, US ZIP, park, or coordinates |
| `get_live_solar_wind_bz` | Active L1 spacecraft (`SOLAR1`/`DSCOVR`/`ACE`), `bt_nt`, `bz_gsm_nt`, proton speed & density, electric field `Ey`, dynamic pressure, L1 transit ETA, current Kp, NOAA `G/R/S` scales, GOES X-ray flare class, and hemispheric power (GW) |
| `get_top_clear_aurora_hubs` | Live ranked viewing corridors (`all`, `us`, `ca`, `uk`, `world`) sorted by Tonight Viewing Score and clear-sky probability |
| `get_3day_kp_forecast` | Official NOAA 3-day 3-hour synoptic Kp forecast slots plus 27-day Bartels solar-rotation storm highlights |

## Client Setup Snippets

### Cursor / Windsurf / Antigravity (`mcp_config.json`)

```json
{
  "mcpServers": {
    "auroraoval": {
      "url": "https://auroraoval.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "auroraoval": {
      "type": "http",
      "url": "https://auroraoval.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http auroraoval https://auroraoval.com/mcp
```

## Open Dataset, Research Guide & Glama Listing

- **Glama Connector:** [https://glama.ai/mcp/connectors/com.auroraoval/aurora-radar](https://glama.ai/mcp/connectors/com.auroraoval/aurora-radar) (inspect tool quality score and test live via MCP Inspector)
- **Research Guide:** [Aurora Forecast vs. Cloud Cover Guide](https://auroraoval.com/guides/aurora-forecast-vs-cloud-cover)
- **3-Way Hub Comparison:** [Tromso vs. Abisko vs. Rovaniemi Clear-Sky Aurora Comparison](https://auroraoval.com/compare/tromso-vs-abisko-vs-rovaniemi-aurora)
- **Lodge & Hospitality Displays:** [Lodge Lobby TV Dashboard](https://auroraoval.com/lodge-lobby-tv-dashboard)
- **Solar Cycle 25 Study:** [Solar Cycle 25 & 26 Clear-Sky Aurora Odds Study](https://auroraoval.com/studies/solar-cycle-25-26-clear-sky-aurora-odds)
- **Clear-Sky Odds Research:** [Clear-Sky Aurora Odds Research Hub](https://auroraoval.com/research/clear-sky-aurora-odds)
- **Open Dataset (CC BY 4.0):** [StoicEnso/solar-cycle-25-aurora-clear-sky-dataset (CC BY 4.0)](https://github.com/StoicEnso/solar-cycle-25-aurora-clear-sky-dataset)

## Video Walkthroughs

Channel: [AuroraOval on YouTube (`@AuroraOvalApp`)](https://www.youtube.com/channel/UC9xEkyr4OKcdWkwq9DEqIUg)

- [Best Northern Lights Forecast App 2027 (Why Kp Lies in Clouds)](https://youtu.be/dIc78oHbFak) (live walkthrough combining L1 solar wind, `< -12°` astronomical darkness, and hourly cloud cover)
- [Why 80% of Aurora Storms Are Clouded Out (Best Aurora Tools 2027)](https://youtu.be/zUsVA8tfNTo) (Solar Cycle 25 reanalysis chart, clear-sky odds, embeddable widgets, and Remote MCP overview)
- [Why Kp 5 Aurora Alerts Wake You Up Under Clouds #shorts](https://youtube.com/shorts/loXyT3CLlbo) (60-second Short explaining why planetary Kp alerts need local cloud filtering)
- [Tromso vs Abisko vs Rovaniemi: 92,502-Hour Clear-Sky Northern Lights Odds](https://www.youtube.com/watch?v=ft30EInQnmI) (92,502-hour clear-sky aurora odds comparison across Tromso, Abisko, and Rovaniemi)
- [Cloud-Adjusted Aurora Forecast API & Live Embed Widget (NOAA Solar Wind + Hourly Clouds)](https://www.youtube.com/watch?v=o9vHmEpU60c) (walkthrough of the [live aurora embed widgets](https://auroraoval.com/widgets) and cloud-adjusted API from AuroraOval (auroraoval.com) by Luli Labs Limited)
- [Northern Lights Lodge Lobby TV Dashboard (Live 4K NOAA Solar Wind + Hourly Cloud Cover)](https://www.youtube.com/watch?v=XUAEXeS2KcA) (walkthrough of the [Northern Lights lodge lobby TV dashboard](https://auroraoval.com/lodge-lobby-tv-dashboard) displaying live 4K NOAA solar wind and hourly cloud cover)

## Example prompts

- "Can I see the Northern Lights tonight in Tromso? Check both solar wind Bz and cloud cover."
- "What is the live IMF Bz, solar wind speed, and L1 arrival ETA right now?"
- "Which aurora viewing corridors in North America have clear skies and high visibility tonight?"
- "Give me the NOAA 3-day Kp forecast and any upcoming G1-G5 storm windows."

## Agent Skill

This repository also includes `SKILL.md` for Agent Skills compatible clients and `skills.sh`.

---

This repository holds the MCP registry listing (`server.json`), client manifest (`mcp.json`), Agent Skill (`SKILL.md`), and documentation. AuroraOval is operated by **Luli Labs Limited** (UK Company No. 16050221). Contact: hello@auroraoval.com.
