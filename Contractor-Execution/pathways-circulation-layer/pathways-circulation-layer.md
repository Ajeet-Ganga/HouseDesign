# 8. Pathways/Circulation Layer

1. This conceptual layer models the physical flow of human movement through and around the structure.
2. It maps hallways, staircases, primary ingress/egress points, and wheelchair accessibility routes.
3. Overhead clearances, door swing radii, and minimum corridor widths are strictly enforced here.
4. It is utilized to evaluate the ergonomic efficiency and safety of fire evacuation routes.
5. Exterior pedestrian pathways, like front sidewalks and garden trails, are also included in this network.
6. **3D volumetric representation:** Circulation is modeled as a 3D volume (swept tunnel), not a 2D line. Each route has a centerline (path nodes) plus `clearance_width_meters` and `clearance_height_meters`. The volume is the extrusion of the clearance cross-section along the centerline (typically vertical extrusion from floor to clearance height). Stairs, bulkheads, and sloping ceilings require segment-specific clearance heights so headroom is validated correctly.
7. **Dynamic object states:** Doors, gates, and other movable elements have multiple states (e.g., closed, open 90°). When open, a door's swing occupies a volume that can overlap a circulation route and temporarily reduce effective width. This layer references structural elements that have a `state_closed` and `state_open` (or equivalent) bounding volume; pathway validation should consider the worst-case or designated state (e.g., door open into corridor) for ADA and egress compliance.