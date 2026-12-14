# Simple House Planner

Floor plan maker and 3D house design for Claude. Describe a home, share a sketch, or share a floor plan image, and Claude draws an editable house plan to scale, floor by floor, in your account. You watch it grow in 2D and 3D, and you can change every wall, door, window and piece of furniture by hand.

## What you can do

- **Design a house plan from a description.** Houses, apartments, cabins, offices, extensions and garages, with rooms, walls, doors, windows, stairs, roofs and a finished site. Claude chooses details that suit the place, and you change whatever you like.
- **Turn a sketch or a floor plan image into an editable plan.** Share a drawing, a blueprint or a real estate floor plan, with one length that you know. Claude traces the walls, openings and rooms to scale and checks the room areas against the printed numbers.
- **Furnish and style rooms.** Kitchens, bathrooms, bedrooms and living rooms, with a furniture catalog, interior design styles, finishes and lighting. Claude can also rebuild a room from photos.
- **See it in 2D and 3D.** A floor plan view, a 3D view, cutaways with the roof off, a walk-through, and the sun and daylight for the location.
- **Design the garden and the site.** Driveway, terrace, trees, plants and ground levels, from a survey if you have one.
- **Plan building systems.** HVAC and ventilation, electrical wiring, lighting, plumbing, data and irrigation on separate layers, with equipment linked across floors, as concept layouts for a professional to review.
- **Check the plan.** The planner finds rooms that do not work, furniture in the way of a door, and solids that overlap in 3D.
- **Print and share drawings.** PDF sheets to scale, and files for CAD and BIM programs.
- **Answer building questions.** 25 calculators for stairs, ramps, flooring, paint, wallpaper, concrete, gravel, pavers, bricks, decks, fences, drywall, insulation, roofing, roof pitch, wall framing, BTU, pool volume, window size, floor area, plan scale, and the size of beds, sofas, dining tables and rugs.

Your plans are stored in your Simple House Planner account. Open them at [simplehouseplanner.com](https://simplehouseplanner.com/) to change them by hand, and export them as PNG, SVG, PDF sheets to scale, DXF, DWG and IFC.

## Try asking

- Design a two-floor family house with three bedrooms and a gable roof, in Freiburg.
- Add a 4 by 6 meter garage to the east side of my lake house.
- Furnish the living room, and leave room to walk through.
- Turn this sketch into a floor plan. The house is 12 meters wide.
- Trace the meeting rooms in this office drawing, then show its supply ducts and returns in 3D.
- Show a furnished floor with the roof off and the walls lowered to one meter.
- Start with a copy of the European house. Show the attic and center a roof window above the desk.
- Use this survey to add the driveway, trees and ground levels around the house.
- Make the plan fill 85% of an A3 sheet, with a separate electrical sheet and a list of the solar panels.
- Check my plan for rooms that do not work.
- How many stairs do I need for a 2.8 meter floor height?
- How much paint do I need for a 4 by 5 meter room?

## Install

In Claude Code:

```
/plugin install simple-house-planner --marketplace T-R3x3r/simple-house-planner-plugin
```

In the Claude apps and ChatGPT, add Simple House Planner from the connector or plugin directory, or add `https://simplehouseplanner.com/mcp` as a custom connector.

## What the plugin contains

- **A connector** to the Simple House Planner MCP server at `https://simplehouseplanner.com/mcp`. Its tools create, change, describe, rename and delete plans in your account, search the furniture catalog, and open the plan in an editor in the chat. The assistant can ask the open editor for a plan picture, a 3D view, a sheet preview or a list of possible overlaps. Building calculators answer questions about stairs, square footage, flooring, paint, concrete, decks, fences, roofs and more.
- **Skills** that guide the assistant through common tasks: designing a house, furnishing a room, tracing a sketch or floor plan, drawing building systems, rebuilding a room from photos and reviewing a plan.

The plugin has no hooks, commands, agents or local programs, and it runs nothing on your computer.

## Sign-in and your data

The calculators and the furniture catalog work without an account. Your plans need a free account: the first time a tool needs it, you sign in at simplehouseplanner.com with Google, an email link or a passkey, and signing in the first time creates the account. You can disconnect the assistant from your account settings at any time.

The server receives what the assistant sends to its tools, such as plan titles and the short scripts that change a plan, and it stores your plans in your account. For a plan or photo in the chat, the assistant can send measurements and geometry alone. If you ask it to keep a drawing as a reference and the host supports file inputs, the tool downloads a copy and stores it in the project. When the assistant inspects a view, the open editor returns a picture of the model or print preview to the chat. Tracing overlays are excluded. Saved renderings are stored with the project. The editor in the chat loads from simplehouseplanner.com and connects only to it. The plugin sends nothing to any other service. The [privacy policy](https://simplehouseplanner.com/privacy/) says what is stored, for how long, and how to delete it.

## Support

Write to support@simplehouseplanner.com or use the [contact page](https://simplehouseplanner.com/contact/).

Plans are design aids. They do not replace the work of an architect or a check against local building rules.
