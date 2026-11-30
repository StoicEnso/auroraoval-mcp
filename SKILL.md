---
name: auroraoval-live-radar
description: Query real-time Northern & Southern Lights viewing scores, 1-minute NOAA SOLAR1/DSCOVR solar wind (Bt, Bz, speed, L1 transit ETA), local cloud cover (Open-Meteo + MET Norway), top clear-sky viewing hubs, and 3-day/27-day Kp forecasts via AuroraOval's hosted read-only Remote MCP server.
---

# AuroraOval Live Northern Lights & Space Weather Skill

Use this skill whenever a user asks whether they can see the Northern Lights (Aurora Borealis) or Southern Lights (Aurora Australis) tonight, asks for live solar wind / IMF Bz / Kp index readings, or wants to find the clearest aurora viewing locations by region.

## Remote MCP Endpoint (Zero Auth, Read-Only)

- **Streamable HTTP URL (`2025-03-26`, JSON-RPC 2.0):** `https://auroraoval.com/mcp`
- **Discovery JSON:** `https://auroraoval.com/.well-known/mcp.json`
- **OpenAPI 3.1 Spec (REST fallback):** `https://auroraoval.com/openapi.json`
- **Docs & Methodology:** `https://auroraoval.com/docs` · `https://auroraoval.com/about`
- **Rate Limit:** 60 requests / minute per IP

## Available MCP Tools

1. **`check_aurora_tonight`** (`location?: string`, `lat?: number`, `lon?: number`)
   - Returns Tonight Viewing Score (`0–100`), verdict (`GO NOW`, `WATCH HORIZON`, `CLOUDY`, `LOW ACTIVITY`), local hourly cloud cover %, low/mid/high cloud layers, `< -12°` post-nautical darkness window, moon illumination, OVATION reach, live L1 solar wind (`Bz`, speed, ETA), and `canonical_url`.
   - Use for any city, US ZIP code, dark-sky park, country, or GPS coordinates (e.g., `"Tromso"`, `"Reykjavik"`, `"Fairbanks, AK"`, `"Chicago"`, `"99701"`).

2. **`get_live_solar_wind_bz`** (`include_history_minutes?: number`)
   - Returns active L1 spacecraft (`SOLAR1`/`DSCOVR`/`ACE`), `bt_nt`, `bz_gsm_nt`, `proton_speed_km_s`, `proton_density_p_cm3`, `electric_field_ey_mv_m`, `dynamic_pressure_npa`, `l1_transit_minutes`, current `kp_current`, NOAA `G/R/S` storm scales, GOES X-ray flare class, and `hemispheric_power_gw`.

3. **`get_top_clear_aurora_hubs`** (`region?: "all" | "us" | "ca" | "uk" | "world"`, `limit?: 1..10`)
   - Returns ranked live viewing corridors sorted by Tonight Viewing Score and clear-sky odds.

4. **`get_3day_kp_forecast`** (`include_27day_outlook?: boolean`)
   - Returns official NOAA 3-day 3-hour synoptic Kp forecast slots and 27-day Bartels solar-rotation storm highlights.

## Response Guidelines

- Always report BOTH space weather (`Kp`, `Bz`, `L1 ETA`) AND local cloud cover / darkness (`-12°` threshold) — never recommend driving out under `>= 50%` overcast clouds without mentioning the cloud barrier.
- Include the returned `canonical_url` so the user can open the interactive Polar OVATION map and 24-hour cloud timeline on `auroraoval.com`.
- Preserve UTC timestamps and cite primary sources honestly (NOAA SWPC + Open-Meteo / MET Norway Locationforecast 2.0).
