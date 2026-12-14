---
name: furnish-room
description: Furnish one named room of a Simple House Planner plan with items from the catalog, against its walls and with clearances. Use when someone asks to furnish or rearrange a room.
---

# Furnish a room

Tools: `list_projects`, `describe_plan`, `search_furniture`, `edit_project`, `open_editor`, `show_view`, `check_3d_overlaps`.

1. Find the plan with `list_projects` if the person did not name one in this chat, call `describe_plan` and find the room, its doors, its windows and its size.
2. For a fresh layout, call `plan.furnish(room, {style})`. This replaces floor furniture and built-ins. The result lists new `ids` and the grouped, hidden or service-linked pieces it `kept`. Layouts start at 0. If `layouts` exceeds 1, try `{layout: 1}`. Use `{kind: "Family room"}` for a media or games room. To reproduce a photograph or keep existing fixtures in their exact positions, place or edit individual pieces instead. `plan.style(name, room)` dresses the floor, walls, ceiling and furniture in Modern, Scandinavian, Japandi, Industrial, Mediterranean, Classic, Mid-century, Boho, Coastal or Farmhouse.
3. Find items with `search_furniture`, for example "bed", "sofa", "curtains" or "w:1200 table".
4. Place items with `plan.against(wall, offset, item, room)` so that their back, or a bed's head, stands against a wall. Keep 900 mm free in front of beds, sofas and counters, and keep door swings and windows free. Curtains and blinds placed with `plan.against` at a window's offset fit that window by themselves.
5. Free-standing items such as tables use `plan.furniture(floor, item, at, rotation)`.
6. Fitted furniture such as kitchen counters, wall cabinets, a pantry, closets, shelves, a bench seat or a desk uses `plan.alongWall(wall, start, end, style, room)`, from one offset along the wall to another; put a sink or hob from the catalog on a counter with `plan.against`.
7. Read the warnings in the result and fix every one before you finish: overlaps, door swings, furniture in the way through a door, cupboards, appliances and toilets without 600 mm free in front, tall furniture in front of windows, and a room that furniture cuts in two. Use `open_editor` once if needed, then `check_3d_overlaps` with the placed IDs in `focus`. Check contact against shelves, worktops and windows in a picture using `show_view` with `view:"3d",image:true` and the relevant `focus` IDs. Preserve intentional contacts.
