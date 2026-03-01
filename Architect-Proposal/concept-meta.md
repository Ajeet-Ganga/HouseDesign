# House Design — Conceptual Proposal (Type 1)

This document defines a **high-level conceptual schema** for discussing and proposing a house with clients. It is intended for early-stage architectural proposals: initial layouts, estimated costs, and a clear idea of how the house will look—without exact coordinates or trade-level detail. It supports generating high-level images and cost summaries.

---

### **Purpose**

- Present initial proposals and alternatives.
- Communicate overall layout, adjacencies, and relative room sizes.
- Describe look and feel for visualizations and renderings.
- Provide order-of-magnitude cost estimates by major system.
- **Not** for construction: no coordinates, no UUIDs, no installation phases. For that, use the Contractor-Execution documents.

---

### **Rules for the Conceptual Schema**

1. **Abstract layout only:** Rooms are described by adjacency (which rooms connect), relative size (e.g. small / medium / large or approximate area bands), and floor level. No `[x, y, z]` coordinates.
2. **Visual prompts:** Aesthetics are described in prose and structured fields (materials, lighting mood, style) suitable for image generation and client discussion.
3. **Cost estimates:** Budget is broken down by major system (e.g. structure, envelope, electrical, plumbing, HVAC, finishes). Values are ranges or order-of-magnitude; no line-item quotes.
4. **No unique IDs required:** Elements do not need UUIDs; names or labels are sufficient for this stage.
5. **Layer summaries:** Each system (spatial, structure, envelope, electrical, plumbing, HVAC, lighting, pathways, vehicle, network) is summarized at a high level—intent, key technologies, and overall character—not routing or exact placement.

---

### **Architectural Layers (Conceptual)**

Each layer is summarized in a short document under `Architect-Proposal/`:

- [1. Spatial Dimension Layer](spatial-dimension-layer/spatial-dimension-layer.md)
- [2. Structural Composition Layer](structural-composition-layer/structural-composition-layer.md)
- [3. Envelope/Enclosure Layer](envelope-enclosure-layer/envelope-enclosure-layer.md)
- [4. Electrical Layer](electrical-layer/electrical-layer.md)
- [5. Plumbing/Hydrological Layer](plumbing-hydrological-layer/plumbing-hydrological-layer.md)
- [6. HVAC (Air/Thermal) Layer](hvac-air-thermal-layer/hvac-air-thermal-layer.md)
- [7. Lighting Layer](lighting-layer/lighting-layer.md)
- [8. Pathways/Circulation Layer](pathways-circulation-layer/pathways-circulation-layer.md)
- [9. Vehicle/Transport Layer](vehicle-transport-layer/vehicle-transport-layer.md)
- [10. Network/Smart Home Layer](network-smart-home-layer/network-smart-home-layer.md)

---

### **Conceptual JSON Schema**

The following structure supports abstract layout, visual prompts, and cost estimates.

```json
{
  "concept_proposal": {
    "metadata": {
      "project_name": "Modern Passive House",
      "version": "proposal_v1",
      "description": "Single-family, two-story, passive-house oriented design."
    },
    "abstract_layout": {
      "floors": [
        {
          "floor_label": "ground",
          "rooms": [
            {
              "room_label": "kitchen",
              "relative_size": "medium",
              "approximate_area_sqm": [18, 24],
              "adjacent_to": ["living", "dining", "utility"]
            },
            {
              "room_label": "living",
              "relative_size": "large",
              "approximate_area_sqm": [25, 35],
              "adjacent_to": ["kitchen", "dining", "entry", "patio"]
            }
          ]
        }
      ]
    },
    "visual_prompts": {
      "style": "modern, minimal, passive-house aesthetic",
      "exterior": "clean lines, large windows, light cladding, flat or low-pitch roof",
      "interior_materials": "light wood, white walls, concrete accents",
      "lighting_mood": "bright and airy, emphasis on daylight; warm artificial in evening",
      "key_views": "open kitchen-living-dining; connection to garden from main living"
    },
    "cost_estimates": {
      "currency": "USD",
      "basis": "order_of_magnitude",
      "breakdown": [
        { "system": "site_and_foundation", "range_low": 80000, "range_high": 120000, "notes": "Excavation, foundation, utilities tie-in" },
        { "system": "structure", "range_low": 150000, "range_high": 220000, "notes": "Framing, floors, roof structure" },
        { "system": "envelope", "range_low": 90000, "range_high": 140000, "notes": "Cladding, insulation, windows, air barrier" },
        { "system": "electrical", "range_low": 25000, "range_high": 40000, "notes": "Panel, circuits, outlets, EV prep" },
        { "system": "plumbing", "range_low": 35000, "range_high": 55000, "notes": "Supply, drain, water heater" },
        { "system": "hvac", "range_low": 40000, "range_high": 65000, "notes": "HRV, heating/cooling, ductwork or radiant" },
        { "system": "lighting", "range_low": 8000, "range_high": 15000, "notes": "Fixtures and controls" },
        { "system": "pathways_circulation", "range_low": 5000, "range_high": 12000, "notes": "Stairs, railings, interior circulation" },
        { "system": "vehicle_transport", "range_low": 15000, "range_high": 30000, "notes": "Driveway, garage, EV charger" },
        { "system": "network_smart_home", "range_low": 5000, "range_high": 15000, "notes": "Data, security, automation" },
        { "system": "finishes", "range_low": 80000, "range_high": 120000, "notes": "Flooring, paint, trim, fixtures" }
      ],
      "total_range": { "low": 493000, "high": 772000 }
    },
    "layer_summaries": {
      "spatial": "Two-story, open main floor, defined private zones upstairs.",
      "structural": "Wood frame, slab on grade, optional basement.",
      "envelope": "High insulation, continuous air barrier, triple-glazed windows.",
      "electrical": "200 A service, solar-ready, EV circuit in garage.",
      "plumbing": "Central water heater, standard wet zones.",
      "hvac": "HRV plus heat pump or radiant; no fossil fuel.",
      "lighting": "Daylight-first; LED throughout, simple controls.",
      "pathways": "Single main stair; ADA-friendly main floor where possible.",
      "vehicle": "Single or double garage, driveway, EV charging.",
      "network": "Structured cabling, Wi-Fi, basic smart home readiness."
    }
  }
}
```

Use this schema to drive client discussions, early visualizations, and high-level cost comparisons. For construction and coordination, use the Contractor-Execution blueprint and layer documents.
