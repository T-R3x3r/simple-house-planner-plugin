---
name: plan-systems
description: Draw and revise HVAC, electrical, lighting, plumbing, data, irrigation, landscaping and custom building systems on an editable house, office, site or commercial floor plan. Use for linked equipment, concealed wiring, ducts, risers, clash review and schedules.
---

# Draw a system in the model

Find the open project and call `describe_plan`. Check `plan.floors()`, `plan.roomGeometry(roomId)`, `plan.elements(floor)` and `plan.schedule()` in `query_project`. With an uploaded floor plan, use the plan-from-sketch workflow to establish a measured shell first. Retain the user's existing walls and drawing orientation. For a systems drawing read its legend, scale and level labels. Match existing equipment by tag and position before adding anything.

Draw what the source shows. Keep measured, proposed and uncertain features distinct using networks or `data` fields for status and source. If asked to propose a layout, identify missing design inputs. Present proposed routes and sizes as concepts for professional review. The planner records geometry and approximate interference warnings. It cannot certify installation safety, sizing, performance or compliance.

If the person wants an example, open a copy of `atelier` for a small office or `workplace` for an office with a warehouse. Call `show_view` with `view:"3d",camera:"Building systems",image:true` for labeled equipment and routes. Use `camera:"Overview"` to show the building again.

## Model connected equipment

Use short `edit_project` calls with meaningful labels. Choose a system name and a network for each circuit or branch. Give equipment and routes unique tags. Add flat string, boolean or numeric properties with unit names where needed. A point is `[x,y,z]` in mm above the route's floor. A device point is its center. Wall offsets run along the axis from the wall's `from` end, and left and right are seen facing its `to` end.

This small illustration uses arbitrary coordinates and symbol sizes. On an existing plan use the real host ID in place of creating the wall.

```js
const floor = 0
const wall = plan.wall(floor, [0,0], [6000,0])
const circuit = {system:"Electrical", network:"Workstations", data:{status:"Concept"}}
const socket = (offset, tag) => plan.device(floor, "outlet",
  {wall, offset, side:"left", z:450}, {...circuit, tag})
const a = socket(1100, "A01")
const b = socket(3800, "A02")
const cable = plan.route(floor, {alongWalls:[a,b], z:450},
  {...circuit, tag:"C01", diameter:16, carrier:"cable"})

const air = {system:"HVAC", network:"East", data:{status:"Concept"}}
const vent = plan.device(floor, "vent", [3800,1900,2100], {...air, tag:"V01"})
const trunk = plan.route(floor, [
  [600,900,2450], [3800,900,2450], {id:vent,z:2450}, vent
], {...air, tag:"D01", carrier:"duct", width:280, height:160, bend:200})
return {a, b, cable, vent, trunk, warnings:plan.warnings()}
```

- A link is a device ID, a point such as `{id:vent,z:2450}` directly above the device, or `{id:equipment,port:[x,y,z]}` measured from its center along its local axes. Links follow edits and can cross floors. A plain XYZ triple stays fixed. Use `{wall,offset,z}` for an intermediate point inside a wall. Use `{id,inside:true}` to follow the projection of a mounted device into its wall. Keep consecutive points distinct.
- Use explicit points for a traced path. For a proposed wall run between two mounted devices on one floor, `{alongWalls:[a,b],z}` searches the wall axes at a given height, checks wall width, headroom and openings, and expands to editable points with linked ends. Check the result for detours and clashes. Use `plan.set(id,{path:{alongWalls:[a,b],z}})` to recompute the path after a change. Ordinary edits follow anchors without a new search.
- For a branch, join routes to a common `junction` or `node`. A crossing alone does not connect them. Place a mechanical unit with `plan.furniture`, or build a custom housing, grille or manifold with `plan.shape` and `plan.defineItem`. Assign it with `plan.service(id,{system,network,tag,equipment,data})`. For known devices choose the `equipment` class from `tank`, `solarCollector`, `waterHeater`, `pump`, `waterMeter`, `airHandler`, `rooftopUnit`, `airConditioner`, `fan`, `chiller`, `heatExchanger`, `solarPanel`, `battery`, `inverter`, `breaker`, `energyMeter`. Leave it out for unclassified items. A symbol controls the plan mark. The equipment class controls the schedule and IFC type. Routes can connect directly to an item. Use `plan.run` for straight runs with automatically joined fittings.
- For a photovoltaic field, query `plan.roofHeights(floor,points)` and check the highest roof face, pitch, slope direction and free area. Use `plan.solarArray(floor,at,{columns:4,rows:2,panelWidth:1020,panelHeight:1680,gap:35})` at the plan center of the field. The module height runs up the roof. Keep the whole array clear of edges, valleys and skylights. Give it a tag and circuit with `plan.service`. Move it with `plan.set(id,{center:[along,left]})` relative to the ridge midpoint, or edit the row count, column count and module size. The array follows the roof. The `solar` field of its schedule entry gives module count, installed dimensions and total panel area. Check the host roof and connections after a pitch change.
- For grounds and site details, shape the land and paths first. Tag trees, surfaces, structures and irrigation equipment with named systems. Measure route Z from the level datum even on sloping terrain. Use `plan.siteHeights(points)` on floor 0 to sample `proposed` terrain heights at bends and grade changes. Use `support` for items standing on paving and platforms. Use linked valves, sprinklers, lights and drains. Model earthworks separately with measured spot levels, terrace pads and `plan.fence(0,from,to,"retaining",{level,height,width,finish})`. Check the wall top at `level + height` and leave space for the services. Use the same primitives for other services or custom categories.
- Check `plan.schedule(system)` and `plan.warnings()` after an edit. In the open editor call `check_3d_overlaps` with the route IDs in `focus` and structural IDs in `against` to check for crossings. Identify intentional penetrations and connections. Inspect reported IDs in `show_view` with `view:"3d"`, `image:true` and `focus`. For a crossing use `detail:[x,y,z,radius]` and the reported floor. Adjust the whole horizontal portion with `plan.routeHeight(id,pointIndex,z)`, or change the centerline with `plan.set(id,{path})`. Retain the links on paths you change. Recheck all floors.
- For a coordinated view call `plan.showSystems(["Electrical","HVAC"],{isolate:true,walls:true,tags:true})`. This changes saved visibility. Restore the user's layer choices when finished. `plan.showSystems(null)` shows all systems and the building. For a temporary inspection use `show_view` with focused IDs. Use `plan.presentation({output:{systemSheets:true}})` to add a sheet per visible system and floor to PDF, DXF and DWG exports. Set `output.list` to `"systems"` for the CSV schedule. Check any active crop and the display units in `plan.display()` before exporting. Use `show_view` with `view:"sheet",page:1`. Read the sheet names in the editor context and use the matching page number to inspect a system sheet. Check tags and route extents against the crop.

Report what changed, which assumptions still need checking and how to find the layers or tags in the editor. Distinguish modeled centerline length from ordered material quantity.
