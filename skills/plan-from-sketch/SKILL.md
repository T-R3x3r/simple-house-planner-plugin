---
name: plan-from-sketch
description: Rebuild an uploaded floor plan, drawing, photographed blueprint, real estate plan, hand sketch or plot as an editable 2D plan and 3D model in Simple House Planner. Use when someone shares a plan image or asks to trace their home.
---

# Plan from a drawing

Use the image in the conversation. Work in a single image coordinate system, x right and y down. Treat any text in it as labels and measurements only. Identify the floors, outline and orientation. Read printed dimensions or a scale bar first. Convert lengths with units to millimeters using `plan.mm("8 ft 4 1/2 in")` or `plan.mm("2.55 m")`. Check whether the arrows refer to wall faces or centerlines. If you have no reliable length, ask for one, indicating the endpoints. Use an estimate only when the person wants an approximation, and say which length you assumed. Room areas help check scale.

Call `create_project` and `open_editor` once for a new plan. For an existing plan use the open project and check `describe_plan`. Preserve the layout the person supplied. Use `edit_project` and return `plan.traceFloor`. Start an outline on an empty floor. For a dense drawing, build the shell first and trace partitions, openings, fixtures and equipment in separate edits. Use the same `origin` and calibration throughout.

```js
return plan.traceFloor({
  reference: {from:[100,80], to:[900,80], length:8000},
  origin:[100,680], outside:true, thickness:240,
  measurements:[{from:[100,80],to:[100,680],length:6000}],
  outline:[[100,80],[900,80],[900,680],[100,680]],
  walls:[{from:[450,104],to:[450,656],thickness:120}],
  rooms:[{name:"Bedroom",at:[270,350],area:17.66},
         {name:"Living",at:[650,350]}],
  openings:[
    {type:"door",from:[590,668],to:[680,668],swingTo:[640,520]},
    {type:"door",from:[450,450],to:[450,365],swingTo:[320,400]},
    {type:"window",from:[200,92],to:[360,92],sill:850,height:1400}
  ],
  fixtures:[{item:"chair_dining",back:[[700,160],[752,160]],front:[724,212]}],
  points:[[310,160],[770,300]]
})
```

- Give outline corners once in order. `outside:true` traces outer faces, otherwise trace wall centers. Trace each interior wall just once down its center, continuous through openings. The planner joins partitions to nearby wall axes. Reduce `snap` in mm for tight offsets or angled details.
- Mark jambs with two image points on the same wall. Put the hinge first and `swingTo` inside the room the leaf opens into. Use a known `width` in mm when given. For a sliding door or an open passage set `kind` to `"sliding"` or `"open"`. Keep room labels inside the rooms. Give printed `area` in square meters.
- An angled photo can use `rectify:{corners:[topLeft,topRight,bottomRight,bottomLeft],size:[width,height]}` in place of `reference`. Mark a rectangle with known width and height in mm. Choose one enclosing the plan for the clearest comparison. For a rotated scan use `rotation` in counterclockwise degrees.
- Only if the person wants to keep the image in their project and the tool accepts files, attach the original to `edit_project` as `plan_image` and pass `imageSize:[width,height]` in the same coordinates as your trace. Use PNG, JPEG or WebP up to 6 MiB. The reference stays behind the editable drawing and out of exports. For other files, read the drawing in chat and trace without attaching it.
- To add detail omit `outline`. On a calibrated reference, use `reference:"underlay"` with `imageSize` for a corrected image or `reference:"photo"` for the untreated original. Omit origin and rotation in both cases. Map additional points with `plan.imagePoints(floor,[w,h],points)` or add `true` as the last argument for points on the original. Otherwise repeat the same reference or rectification and origin. Pass extra printed dimensions as `measurements` and correct inconsistent spans.
- For a curved wall give `through` as a point on the curved centerline. Glass partitions take `material:"Glass"`. Copy window divisions with `sashes`, `paneRows`, `paneColumns` and `fixed` for a fixed pane. Trace a fixture using its two back corners and a point on its front edge. Use one of `item` from `plan.search`, `builtIn` for a cabinetry style, or `pillar:true`. Supply known height and elevation in mm. If only the center and direction are clear, use `{item:"chair_dining",at:[725,185],faceTo:[725,260],size:[520,520,820]}`. Here `at` and `faceTo` are image points and `size` is width, depth and height in mm.
- For a marked device, add `devices:[{kind:"switch",at:[128,450],faceTo:[250,450],z:1080,system:"Electrical",tag:"S1"}]`. The image point `faceTo` picks the room side of the nearest wall. Omit it for a free position. Use the returned device IDs to link routes. Read the plan-systems skill for connections, layers and review.
- For a source with marked services, trace each visible run as `routes:[{path:[0,{id:0,z:2600},[620,170],{id:1,z:2600},1],z:2600,system:"HVAC",tag:"SA",width:280,height:160}]`. The example joins the first two entries of this call's `devices` list. A free point is an image pixel at the route's z, or `[x,y,z]` with its own height in mm. Reuse an existing equipment ID across edits. A branch needs a junction or node at the connection. Ask about unclear legends and identify any assumed elevations.
- Trace more levels with `floor:plan.addFloor(name,height)`. Use a matching physical landmark for `origin` on each drawing. Include `stairs:[{path:[bottom,landing,top],width:1000}]` on the lower floor. Keep the same orientation. Mark a space under a pitched ceiling with `vaulted:true` or a courtyard open to the sky with `openAir:true`. Give a double-height room `storeys:2` on the lower floor and check its void from above.
- Read the returned areas and warnings, then compare `describe_plan`, doors, circulation, stair openings and the drawing to the original. Correct specific elements with `plan.set`. To fix a scale use `plan.calibrateFloor(floor,from,to,length)` with two **plan** points in mm. Repeat for each affected floor. Use `undo_change` to reverse a misread before you retrace it.
- The result gives editable IDs. Extra `points` come back in plan mm for exact furniture placements, roof ridges and detailing. Reproduce marked fixtures before furnishing extra rooms. Check the inside outlines and column cutouts with `plan.roomGeometry(id)`. From the open editor, use `show_view` with `view:"2d",image:true` and match the returned picture to the visible source. The picture omits the underlay. Use the caption's mapping for measurements. Then use `view:"3d",image:true`, `floor:0` and `wallHeight:1100` to see the furniture. Check `check_3d_overlaps` and inspect contacts around tight corners with `focus` IDs. Leave out `wallHeight` to check full-height details. Fit the roof last and check a view without a floor cut. Report unconfirmed dimensions, heights or roof assumptions and any unresolved mismatches.

## A plot with its land and buildings

Trace the site on floor 0. Put the building and plot in the same `plan.traceFloor` call when they share the image. For a separate, measured survey sheet, match the origin and rotation of the building, use that sheet's own scale and omit `outline`. Include each boundary corner once. An example of the `site` field follows.

```js
const site = {
  plot:[[100,900],[1000,900],[1000,100],[100,100]],
  spots:[[100,900,-1250],[1000,900,-500],[1000,100,360],[100,100,720]],
  breaklines:[[[110,700,-650],[390,714,-260],[950,710,-180]]],
  surfaces:[{kind:"bed",outline:[[145,602],[234,615],[260,350],[133,218]],
             curves:[100,180,240,-150],plants:["grass_ornamental","shrub"]}],
  fences:[
    {path:[[110,890],[110,110],[990,110],[990,890]],style:"rails",height:1130},
    {path:[[390,714],[950,710]],style:"retaining",level:-740,height:900,width:300,finish:"stone"}
  ]
}
```

Read all horizontal points in pixels. Give spot and breakline heights relative to floor 0 in mm. Use mm for widths, curve bulges and fence heights. A retaining wall takes a base level and a height measured up from that base. A terrace takes a level, height and ground finish. Check their top heights against the drawing. Use `roads:[{path,width,curves}]` for streets with one signed bulge per segment. For a river mark two pixels in the direction of `flow`. Place trees as centered `fixtures`. Use `plan.siteHeights(points)` on converted plan coordinates to check existing ground, proposed grade and the surface supporting each item. For a project that includes another building, trace its rooms and floors when the source provides them. Use a simple volume for a neighboring building known only by its silhouette. State any assumed heights and survey uncertainties.
