# ChemPlant Studio MCP Server

[![Live App](https://img.shields.io/badge/Web%20App-chemplantstudio.com-1D4ED8?style=flat-square)](https://chemplantstudio.com)
[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-0F766E?style=flat-square)](https://chemplantstudio.com/mcp)
[![Benchmarks](https://img.shields.io/badge/Validated-NIST%20IAPWS--95%20%26%20DWSIM%209.0.5-047857?style=flat-square)](#independent-quantitative-benchmarks)

Official **Model Context Protocol (MCP)** server and quantitative benchmark repository for **[ChemPlant Studio](https://chemplantstudio.com)** — a browser-native chemical process simulator and equipment design suite running on **Desktop, Tablet, and Smartphone (PWA)** with zero installation.

Connect **Claude, ChatGPT, Cursor, Windsurf, VS Code, or Antigravity** directly to our live remote MCP server to run rigorous chemical engineering calculations in milliseconds.

---

## Remote MCP Endpoint (Zero Install)

- **Endpoint URL**: `https://chemplantstudio.com/mcp`
- **Transport**: Streamable HTTP (JSON-RPC 2.0, MCP `2025-03-26`)
- **LLM Documentation**: `https://chemplantstudio.com/llms.txt`
- **Authentication**: None required (public rate-limited free tier: 60 calls/min per IP)

### Quick Connect (Cursor / Claude Desktop / Windsurf / Antigravity)

Add the following to your `mcp_config.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "chemplant-studio": {
      "url": "https://chemplantstudio.com/mcp"
    }
  }
}
```

---

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `steam_properties` | Exact IAPWS-IF97 water & steam properties (`h`, `s`, `rho`, `Cp`, `tSat`, `pSat`, `phase`) validated against NIST IAPWS-95 |
| `solve_distillation` | Rigorous multistage MESH distillation column solver (`PR`, `SRK`, `NRTL`, `UNIQUAC`, `UNIFAC`, `IDEAL`) |
| `solve_flowsheet` | Steady-state multi-unit chemical process flowsheet solver (Pump, Compressor, Turbine, HEX, Flash/3-Phase LLE Decanter, Valve, Mixer, Splitter, Reactor, Evaporator) with recycle convergence |
| `size_psv_api520` | Official API 520 Part I/II & API 526 Pressure Safety Valve sizing (required area mm² + standard D–T letter orifice) |

### Example `curl` Test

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

Open the full visual PFD simulator, TEMA Bell-Delaware heat exchanger rating, API 520/526 PSV & API 521 flare sizing, and official `.xlsx` datasheet generator directly in your browser:

👉 **[https://chemplantstudio.com](https://chemplantstudio.com)**

- Runs on **Desktop, Tablet, and Smartphone (PWA)** — zero install
- Free Open Beta with **1-Click Google Sign-In**
- Export official **TEMA · API `.xlsx` engineering datasheets**
