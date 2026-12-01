# ChemPlant Studio MCP Server

[![Live Simulator](https://img.shields.io/badge/Free%20Web%20Simulator-chemplantstudio.com-1D4ED8?style=flat-square)](https://chemplantstudio.com/flowsheet-simulator/)
[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-0F766E?style=flat-square)](https://chemplantstudio.com/mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-Active-4F46E5?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers/com.chemplantstudio%2Fchemplant-studio/versions/latest)
[![Benchmarks](https://img.shields.io/badge/Validated-NIST%20IAPWS--95%20%26%20DWSIM%209.0.5-047857?style=flat-square)](#independent-quantitative-benchmarks)

Official **Model Context Protocol (MCP)** remote server and quantitative benchmark repository for **[ChemPlant Studio](https://chemplantstudio.com)** — a browser-native chemical process simulator and equipment design suite built for **chemical and process engineers** (runs on Desktop, Tablet, and Smartphone with zero install).

Connect **Claude, ChatGPT, Cursor, Windsurf, VS Code, or Antigravity** to run rigorous chemical engineering calculations in milliseconds — **no coding, no login, and no local installation required to try it free.**

---

## 1-Minute Quick Start (No Coding Required)

### Option A: Claude.ai / Claude Desktop (Non-Developer Friendly)
1. Open **Settings → Connectors** (or Integrations) in Claude.
2. Click **Add custom connector** and paste this URL:
   ```text
   https://chemplantstudio.com/mcp
   ```
3. Save and ask Claude a chemical engineering question right away — **no account or API key needed for the daily free trial.**

### Option B: Cursor / Windsurf / Antigravity / Claude Desktop JSON
Add this to your `mcp_config.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "chemplant-studio": {
      "url": "https://chemplantstudio.com/mcp"
    }
  }
}
```

### Try Asking Your AI Right Now (Copy & Paste)
- *"Simulate a 20-stage Benzene–Toluene distillation column (5,000 kg/h each, 1 atm, 92°C feed, PR) and tell me the distillate purity and reboiler duty."*
- *"Calculate superheated steam enthalpy, entropy, and density at 40 barA and 400°C."*
- *"Size an API 520 PSV for 10,000 kg/h gas (MW 29, set pressure 10 barG, relieving temp 120°C) and select the API 526 orifice letter."*

---

## Free Trial & Access Policy

| Tier | Access | Daily Quota |
|---|---|---|
| **Component & Model Search** (`list_components`) | No login needed | **FREE · Unlimited** |
| **Anonymous AI Free Trial** | No login / no API key | **2 simulation/sizing runs/day** (`solve_distillation`, `solve_flowsheet`, `size_psv_api520`, `size_pipe_dp`, `size_pump`, `size_compressor`) + **5 steam lookups/day** (`steam_properties`) per IP *(resets `00:00 UTC`)* |
| **Browser Web Simulator** | Free at [chemplantstudio.com/flowsheet-simulator](https://chemplantstudio.com/flowsheet-simulator/) | Visual drag-and-drop PFD & full H&MB stream tables — zero install, identical solver accuracy |
| **Credit Pack & Pro Plan** | API key via [chemplantstudio.com](https://chemplantstudio.com) | **Credit Pack ($9 = 150 credits: 1 for steam/VLE, 3 for sizing/sim)** · **Pro ($19/mo · $190/yr)** for 3,000/mo fair-use + official `.xlsx` datasheets |

- **Remote MCP Endpoint**: `https://chemplantstudio.com/mcp`
- **Transport**: Streamable HTTP (JSON-RPC 2.0, MCP `2025-03-26`)
- **LLM Documentation**: `https://chemplantstudio.com/llms.txt`
- **REST API OpenAPI Spec (Excel / Google Sheets / Python / n8n)**: `https://chemplantstudio.com/api/v1/openapi.json`

---

## Available MCP Tools (8 Tools)

| Tool Name | Free Trial Quota | Description |
|---|---|---|
| `list_components` | **FREE · Unlimited** | Search all supported chemical components (exact keys, formulas, MW, boiling points) and thermodynamic models (`PR`, `SRK`, `NRTL`, `UNIQUAC`, `UNIFAC`, `STEAM_IF97`, `IDEAL`). Call this first to verify component keys. |
| `steam_properties` | **5 / day** *(free · 1 credit)* | Exact IAPWS-IF97 water & steam properties (`h`, `s`, `rho`, `Cp`, `tSat`, `pSat`, `phase`) validated against NIST IAPWS-95 |
| `size_pipe_dp` | **2 / day** *(shared · 3 credits)* | Line sizing & pipe pressure drop (Darcy-Weisbach / Churchill, Crane TP-410 fittings, ASME B36.10M, erosion velocity, 2-phase flow regime) |
| `size_pump` | **2 / day** *(shared · 3 credits)* | API 610 centrifugal pump sizing (TDH, suction/discharge friction, NPSHa cavitation margin, HI viscosity correction, shaft & motor kW) |
| `size_compressor` | **2 / day** *(shared · 3 credits)* | API 617/618 single- & multi-stage real-gas compressor sizing (polytropic head, Z-factor, stage discharge T, shaft/motor kW, intercooler duty) |
| `size_psv_api520` | **2 / day** *(shared · 3 credits)* | Official API 520 Part I/II & API 526 Pressure Safety Valve sizing (required area mm² + standard D–T letter orifice) |
| `solve_distillation` | **2 / day** *(shared · 3 credits)* | Rigorous multistage MESH distillation column solver (`PR`, `SRK`, `NRTL`, `UNIQUAC`, `UNIFAC`, `IDEAL`) |
| `solve_flowsheet` | **2 / day** *(shared · 3 credits)* | Steady-state multi-unit chemical process flowsheet solver (Pump, Compressor, Turbine, HEX, Flash/3-Phase LLE Decanter, Valve, Mixer, Splitter, Reactor, Evaporator) with recycle convergence |

### Example `curl` Test (Works Without Any Key)

```bash
curl -s -X POST https://chemplantstudio.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "solve_distillation",
      "arguments": {
        "feedFlowsKgH": {"Benzene": 5000, "Toluene": 5000},
        "feedTempC": 92,
        "topPressBarA": 1.01325,
        "totalStages": 20,
        "feedStage": 10,
        "refluxRatio": 2.0,
        "distillateMoleFrac": 0.5,
        "thermoModel": "PR"
      }
    }
  }'
```

---

## Independent Quantitative Benchmarks

All solver results below were cross-validated head-to-head against **NIST IAPWS-95 (`CoolProp`)**, **`thermo`**, and **DWSIM 9.0.5** under identical public conditions:

| Benchmark Case | Key Metric | ChemPlant Studio | Reference (NIST / DWSIM 9.0.5) | Deviation |
|---|---|---:|---:|---:|
| **Benzene–Toluene 20-Stage Column** (`PR`, 1 atm, 92°C 2-phase feed, RR=2.0) | Top T / Distillate Purity / Reboiler Duty | `79.91°C` · `99.30 wt%` · `1,346.7 kW` | `79.78°C` · `99.29 wt%` · `1,306.8 kW` (DWSIM 9.0.5) | **`+0.13°C` · `+0.01%p` · `+3.05%`** |
| **Propane–n-Butane 15-Stage High-P Column** (`PR`, 10 barA, RR=2.5) | Top·Bot T / C3 Purity | `27.22 / 67.99°C` · `98.79 wt%` | `27.31 / 68.12°C` · `98.48 wt%` (DWSIM 9.0.5) | **`-0.09°C` · `+0.31%p`** |
| **High-P Superheated Steam** (`STEAM_IF97`, 40 bar 400°C / 80 bar 500°C) | Enthalpy `h` | `3,204.6 / 3,377.9 kJ/kg` | `3,214.5 / 3,399.5 kJ/kg` (NIST IAPWS-95) | **`-0.31%` · `-0.63%`** |
| **CH₄ Real-Gas Compressor** (`4→20 kG`, η=80%, `PR`) | Shaft Power / Outlet T | `323.76 kW` · `159.6°C` | `323.28 kW` · `160.5°C` (NIST CoolProp) | **`+0.15%` · `-0.9°C`** |
| **N₂ Compressor** (`0→9 kG`, η=78%, `PR`) | Shaft Power / Outlet T | `512.31 kW` · `379.0°C` | `512.81 kW` · `379.2°C` (NIST CoolProp) | **`-0.10%` · `-0.2°C`** |
| **Water + Toluene Immiscible Boiling** (`86°C`, `NRTL`, hetero-azeotrope `84.4°C`) | Vaporization Duty / Vapor Frac | `1,949.7 kW` · `VF 0.6428` | `1,939.0 kW` · `VF 0.6426` (NIST / Perry's) | **`+0.55%` · `+0.03%`** |
| **3-Phase LLE Decanter** (`H₂O + Toluene`, `25°C`, `NRTL`) | Organic / Aqueous Purity | `99.97 wt%` / `99.95 wt%` | `99.95 wt%` / `99.95 wt%` (DECHEMA / NIST) | **`+0.02%p`** |

---

## Interactive Web Application

Need visual flowsheet editing, full H&MB stream tables, TEMA Bell-Delaware heat exchanger design, API 520/526 PSV & API 521 flare sizing, or official `.xlsx` datasheets?

👉 **[Open ChemPlant Studio Free Web Simulator](https://chemplantstudio.com/flowsheet-simulator/)**

- Runs on **Desktop, Tablet, and Smartphone (PWA)** — zero install
- Free Open Beta with **1-Click Google Sign-In**
- Export official **TEMA · API `.xlsx` engineering datasheets**
