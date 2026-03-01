# House Design

A structured documentation system for describing a house across two stages: **architectural proposal** (high-level, for discussion and visuals) and **contractor execution** (full detail for construction and trades).

---

## Structure

The repository is split into two top-level folders:

| Folder | Purpose |
|--------|--------|
| **Architect-Proposal/** | Type 1: High-level concepts—layout ideas, look and feel, cost ranges. No coordinates or trade-level detail. |
| **Contractor-Execution/** | Type 2: Full execution blueprint—coordinates, UUIDs, clearances, installation phases. Sufficient for individual contractors. |

Each folder contains:

- A **meta document** (schema + rules): `concept-meta.md` or `execution-meta.md`
- **10 layer folders** (one per system): spatial dimension, structural composition, envelope/enclosure, electrical, plumbing, HVAC, lighting, pathways/circulation, vehicle/transport, network/smart home

```
HouseDesign/
├── README.md
├── Architect-Proposal/
│   ├── concept-meta.md          ← Entry: conceptual schema and rules
│   ├── spatial-dimension-layer/
│   ├── structural-composition-layer/
│   ├── envelope-enclosure-layer/
│   ├── electrical-layer/
│   ├── plumbing-hydrological-layer/
│   ├── hvac-air-thermal-layer/
│   ├── lighting-layer/
│   ├── pathways-circulation-layer/
│   ├── vehicle-transport-layer/
│   └── network-smart-home-layer/
└── Contractor-Execution/
    ├── execution-meta.md        ← Entry: blueprint grammar and JSON schema
    ├── spatial-dimension-layer/
    ├── structural-composition-layer/
    ├── envelope-enclosure-layer/
    ├── electrical-layer/
    ├── plumbing-hydrological-layer/
    ├── hvac-air-thermal-layer/
    ├── lighting-layer/
    ├── pathways-circulation-layer/
    ├── vehicle-transport-layer/
    └── network-smart-home-layer/
```

---

## Usage

### Type 1: Architect-Proposal (concept stage)

**Use when:** Presenting options to clients, estimating cost, or generating high-level images.

**Start with:** [Architect-Proposal/concept-meta.md](Architect-Proposal/concept-meta.md)

- **Abstract layout** — Rooms by adjacency and relative size (e.g. small/medium/large); no `[x, y, z]`.
- **Visual prompts** — Style, materials, lighting mood, key views for renderings.
- **Cost estimates** — Budget ranges by major system (structure, envelope, electrical, plumbing, HVAC, etc.).

Layer docs under `Architect-Proposal/` summarize each system’s intent and technologies only—no routing or exact placement.

### Type 2: Contractor-Execution (construction stage)

**Use when:** Issuing documents to contractors and trades, or building a precise digital twin.

**Start with:** [Contractor-Execution/execution-meta.md](Contractor-Execution/execution-meta.md)

- **Blueprint grammar** — 3D coordinates, UUIDs, layer independence, intersection nodes, scope hierarchy, clearances, planned vs as-built, installation phases.
- **JSON schema** — Full nested blueprint (floors, rooms, structure, electrical, plumbing, pathways, etc.).

Layer docs under `Contractor-Execution/` are the technical specs for each trade (wire gauges, pipe sizes, load limits, routing).

---

## Summary

| | Architect-Proposal | Contractor-Execution |
|---|-------------------|----------------------|
| **Audience** | Architect, client, visualizations | Contractors, trades, BIM/tools |
| **Detail** | Abstract layout, visuals, cost ranges | Coordinates, IDs, clearances, phases |
| **Entry doc** | `concept-meta.md` | `execution-meta.md` |
| **Layers** | High-level summaries | Full specifications |

Use **Architect-Proposal** to discuss and propose; use **Contractor-Execution** to build.
