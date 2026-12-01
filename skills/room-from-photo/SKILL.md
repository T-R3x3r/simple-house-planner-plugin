---
name: room-from-photo
description: Rebuild a real room in 3D from 1 to 4 photos, then restyle it. Use when someone shares photos of a room and wants it as a plan or a 3D model, or wants to see it with new floors, colors or furniture.
---

# Room from a photo

Tools: `create_project`, `open_editor`, `edit_project`, `search_furniture`, `save_rendering`.

The photos stay in the chat. Send the tools only the numbers and the words that you read from them.

1. Ask for 2 to 4 photos taken from the room's corners when the person has only one. Ask for one real length, such as the width of a wall or the ceiling height. Without one, scale from sizes you know: a door is 2000 to 2100 high and about 800 to 900 wide, a kitchen counter is 900 high, a bed is 2000 long.
2. Read the room from the photos, in millimeters: the inside corners, the ceiling height, each door and window by its wall, its offset from the wall's left end as seen from inside, its width, height and sill, the floor and wall finishes and colors, counters and cabinets, and each piece of furniture by one or two plain catalog words, such as sofa, armchair, dining chair or potted plant, its size, its place and its colors. `search_furniture` shows which words the catalog knows.
3. Call `create_project` with a short title and `open_editor` with its `project_id`.
4. Build the room with one `edit_project` call: `plan.roomFromSurvey({name, outline, height, floorFinish, wallFinish, wallColor, openings, builtIns, furniture})`. Kitchen counters, wall cabinets and wardrobes go in `builtIns`, and an island takes `from` and `to`. Read the warnings and fix what moved, what overlaps and what the catalog does not have.
5. For each photo, call `plan.camera(name, eye, target, fov)` in an `edit_project` call of its own: the eye is where the camera stood, at its height above the floor (about 1500 for a photo by hand), the target is the point in the middle of the photo, and fov is the vertical angle of view of the editor's 4:3 picture (about 50 for a phone's main camera held sideways, 90 for its wide camera). The editor goes to that view, and its next picture shows the room from there.
6. Compare that picture with the photo. Fix the outline, the openings, the furniture and the colors until they agree, and move the camera when only the view differs.
7. Tell the person that the room is approximate, and which parts you were unsure of.

## Restyle the room

- Change the plan: other finishes and colors with `plan.set` and `plan.finishFace`, and other furniture with `plan.furniture`, `plan.against` and `plan.remove`. The person sees each change in the editor.
- When you can make images, make a photoreal rendering of the new style: take the room from the photo and use the matched picture from the editor as a guide to its layout. Keep each image with `save_rendering`.
