# CNC Common Spec (CCS)

> **An open standard for the data layer between CNC machine tools and their controllers — and from product drawings down to G-code.**

CNC machining today is a tower of vendor-specific integrations. A typical line has:

- A **machine** from one vendor (Hanwha Precision Machinery, DMG Mori, Mazak, Doosan, Hyundai-Wia, ...)
- A **controller** from another (FANUC, Siemens, Mitsubishi, Heidenhain, ...)
- **Drawings / CAD** in yet another format (STEP, IGES, DXF, native Solidworks/Fusion)
- A **CAM** package per shop (Mastercam, Fusion 360, NX CAM, ESPRIT)

Every pair of vendors requires custom integration. Every drawing change requires CAM rework. Every shop reinvents the same scheduling, traceability, and quality plumbing.

**CCS aims to define one shared schema** so:
- **Customers** can swap any machine, any controller, any CAM tool without rebuilding integrations
- **Vendors** can ship one CCS export instead of N customer-specific connectors
- **Tool builders** can target a single schema and reach every machine on the floor

## Status

**Pre-RFC — repository placeholder.** The [aoi-common-spec](https://github.com/DrJinHoChoi/aoi-common-spec) sister project (open standard for SMT AOI inspection) is the mature reference; CCS will follow the same governance and document model.

A v0.1 RFC is planned once we have the first vendor partner committed (likely Hanwha Precision Machinery × FANUC pairing).

## What this will define

| Layer | Schema |
|-------|--------|
| **Drawing** | Normalised geometry + tolerances + materials (vendor-neutral wrap around STEP / IGES) |
| **Plan** | Operations, toolpaths, cutting parameters, fixtures — independent of any specific CAM |
| **Machine adapter** | Machine-specific spindle / axis / sensor protocol (Hanwha, DMG, Mazak, ...) |
| **Controller adapter** | G-code / M-code / probe routine emission (FANUC, Siemens, Mitsubishi, ...) |
| **Verdict / event** | Real-time machining feedback (sensor stream, tool wear, scrap, cycle metrics) |

Same shape as AICS at the inspection layer, just one stage upstream in the production flow.

## Why CCS now

The robotics + AI hardware boom is multiplying CNC demand:
- Humanoid robot factories will run thousands of CNC lines for joints, frames, end effectors
- Each AI accelerator (NVIDIA Blackwell, custom ASICs) needs precision-machined enclosures, heatsinks, brackets
- EV battery and motor housings are CNC-bottlenecked

The vendor-fragmentation tax compounds at the same time the volume explodes. A neutral schema published *now* — before any single vendor consolidates the layer — is the same opportunity AICS had in inspection.

## Companion projects

- [aoi-common-spec](https://github.com/DrJinHoChoi/aoi-common-spec) — AOI inspection schema + adapter contract (BSD-3)
- [aoi-sentinel](https://github.com/DrJinHoChoi/aoi-sentinel) — reference implementation: Mamba-RL false-call filter for SMT AOI, with vendor adapters for Saki / Koh Young / generic CSV

The same architectural patterns (vendor adapter SDK, edge box + trainer topology, Lagrangian PPO under hard safety constraint) carry over to CCS — only the cost matrix and the safety constraint change.

## Governance (planned)

Identical model to AICS RFC-001 §11:
- v0.1 → v0.x: sole editor (DrJinHoChoi)
- v1.0+: multi-editor by simple majority, 14-day comment window for breaking changes
- Any vendor or customer that ships a conformant adapter may nominate one editor
- Public mailing list, public issue tracker

This is intentional: a standard owned by a single party is an enclosure, not a standard.

## License

[BSD 3-Clause](LICENSE) — schema, RFC text, JSON Schema files, and example code freely usable. Same terms as the AICS sister project.

## Contributing

Until the v0.1 RFC lands:
- **Vendors** (machine or controller): open an issue describing your output schema; we'll fold it into the v0.1 draft.
- **Customers**: open an issue with the integration pain points that hurt most in your shop.
- **Tool builders** (CAM, MES, scheduling): tell us where existing schemas (STEP-NC, MTConnect) are insufficient.

---

*Last updated: 2026-05-05 — placeholder repository pending v0.1 RFC.*
