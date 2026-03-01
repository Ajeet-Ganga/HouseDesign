Designing a comprehensive digital twin of a house is a complex but fascinating systems engineering challenge. To accurately capture the architecture and systems of a home, we need a robust, hierarchical data structure that treats the building not just as walls and a roof, but as a living, breathing machine with interconnected networks.

This document is the **execution blueprint**: the strict grammar and JSON schema for construction. It is intended to be sufficient for individual contractors and trades—with coordinates, UUIDs, clearances, and installation phases. For high-level proposals and cost estimates, use the Architect-Proposal documents instead.

Here is the structured blueprint grammar and the JSON schema to represent a house across multiple systems.

---

### **Rules for Describing the House (The Blueprint Grammar)**

To ensure the JSON remains machine-readable, scalable, and logically sound, any digital description of the house must follow these rules:

1. **Agnostic Spatial Coordinates:** Every physical object or system node (like a wall or a light switch) must exist in a 3D coordinate space `[x, y, z]`. The center point of the ground floor acts as `[0, 0, 0]`.
2. **Universal Unique Identifiers (UUID):** Every element (a specific pipe, a specific door) must have a UUID. This allows layers to reference each other.
3. **Strict Layer Independence:** A layer should only contain properties relevant to its domain. For instance, the plumbing layer defines a pipe's water pressure, while the physical layer defines the wall cavity that pipe runs through.
4. **Intersection Mapping (Nodes):** When layers interact, they use connection nodes. An electric water heater is a node that exists in both the Plumbing Layer (water inlet/outlet) and the Electrical Layer (power supply), linked by its UUID.
5. **Scope-Based Hierarchy (Parent-Child):** Systems are owned by the smallest scope that fully contains them. **Site** holds main tie-ins (water, sewer, electrical grid). **House** holds main trunks (plumbing stacks, HVAC trunks, load-bearing exterior walls). **Floor** holds sub-panels, branch ductwork, floor-level structure. **Room** holds terminals only (outlets, switches, faucets, registers). Systems at House or Floor level *intersect* rooms via `room_ref` or `intersects_rooms`; they are not contained by a single room.
6. **Tolerances and Bounding Volumes:** Physical objects declare a *physical profile*: actual dimensions plus required clearances for installation and maintenance. This enables clash detection (e.g., a pipe needs a larger hole than its diameter). Use bounding boxes or clearance volumes where appropriate.
7. **Design Intent vs. As-Built:** Coordinates may carry `planned` (design intent) and optionally `as_built` (field-verified). When present, `as_built` reflects the installed reality and overrides `planned` for clash and maintenance queries.
8. **Construction Timeline (4th Dimension):** Metadata and elements may include `installation_phase` or a `timeline` so the model can represent the sequence of assembly (e.g., rough-in before finishes) and support phased validation.

---

### **Architectural Layers**

Here are the primary layers required to describe the building's complete anatomy. Each layer document in this folder contains the detailed specification for that trade.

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

### **The JSON Architecture representation**

Here is how these rules and layers translate into a nested JSON blueprint.

```json
{
  "house_blueprint": {
    "metadata": {
      "project_name": "Modern Passive House",
      "coordinate_system": "meters",
      "origin_point": "center_ground_floor",
      "timeline": {
        "phases": ["site", "structure", "rough_in", "envelope", "finishes"],
        "current_phase": "rough_in"
      }
    },
    "layers": {
      "spatial_dimension_layer": {
        "floors": [
          {
            "floor_id": "f_ground",
            "elevation": 0.0,
            "rooms": [
              {
                "room_id": "r_kitchen",
                "dimensions": {"width": 5.0, "length": 6.0, "height": 3.0}
              }
            ]
          }
        ]
      },
      "structural_composition_layer": {
        "elements": [
          {
            "element_id": "wall_north_01",
            "type": "load_bearing",
            "material": "concrete_block",
            "installation_phase": "structure",
            "coordinates": {
              "planned": {"start": [-2.5, 3.0, 0], "end": [2.5, 3.0, 0]}
            },
            "physical_profile": {
              "thickness_meters": 0.2,
              "clearance_required_meters": 0.25
            }
          }
        ]
      },
      "electrical_layer": {
        "scope": "house",
        "panels": [
          {
            "panel_id": "main_breaker_01",
            "capacity_amps": 200,
            "circuits": [
              {
                "circuit_id": "circ_kitchen_appliances",
                "breaker_amps": 20,
                "nodes": [
                  {
                    "node_id": "outlet_kitch_01",
                    "type": "receptacle_20A",
                    "room_ref": "r_kitchen",
                    "location_ref": "wall_north_01",
                    "coordinates": {
                      "planned": [-1.0, 3.0, 0.4]
                    },
                    "lifecycle": {
                      "installation_phase": "rough_in",
                      "expected_lifespan_years": 25,
                      "accessibility": "exposed"
                    }
                  }
                ]
              }
            ]
          }
        ]
      },
      "plumbing_layer": {
        "scope": "house",
        "supply_lines": [
          {
            "line_id": "pipe_cold_main",
            "material": "copper",
            "diameter_inches": 0.75,
            "flow_direction": "inbound",
            "intersects_rooms": ["r_utility", "r_kitchen"],
            "coordinates": {
              "planned": {"start": [4.0, -5.0, -0.5], "end": [4.0, 0, 0.5]}
            },
            "nodes": [
              {
                "node_id": "valve_main_shutoff",
                "type": "ball_valve",
                "coordinates": {
                  "planned": [4.0, -5.0, -0.5]
                },
                "lifecycle": {
                  "expected_lifespan_years": 30,
                  "accessibility": "exposed_in_basement"
                }
              }
            ]
          }
        ]
      },
      "pathways_layer": {
        "circulation_routes": [
          {
            "route_id": "path_front_to_kitchen",
            "clearance_width_meters": 1.2,
            "clearance_height_meters": 2.0,
            "accessibility_rating": "ADA_compliant",
            "path_volume": {
              "centerline_nodes": [
                {"x": 0, "y": -6, "z": 0},
                {"x": 0, "y": 0, "z": 0}
              ],
              "extrusion": "vertical",
              "clearance_height_meters": 2.0
            }
          }
        ]
      }
    }
  }
}
```
