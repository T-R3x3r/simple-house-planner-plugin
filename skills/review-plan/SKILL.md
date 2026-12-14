---
name: review-plan
description: Check a Simple House Planner plan against the planning conventions and its warnings, and list the fixes before making them. Use when someone asks whether a plan works or what to improve.
---

# Review a plan

Use `list_projects`, `describe_plan`, `query_project`, `open_editor`, `check_3d_overlaps`, `show_view` and `edit_project`.

1. Find the plan with `list_projects` if the person did not name one in this chat, and call `describe_plan` for every floor.
2. Check the facts and the warnings: every room is enclosed and reachable, bedrooms and bathrooms have sensible areas, habitable rooms have a window, hallways are at least 1000 mm wide, a stair reaches each upper floor, no furniture stands in the way through a door or in front of a window, and closets, appliances and toilets have 600 mm free in front.
3. Use `query_project` for questions the description does not answer, for example the free length of a wall.
4. Open the plan once with `open_editor` if needed. Call `check_3d_overlaps` for furniture, built-ins and downpipes, then use `focus` IDs for custom shapes, services or roof work. Use `against` to compare specific sets. Inspect a reported intersection with `show_view` using `view:"3d"`, `image:true`, that floor and `detail:[x,y,z,800]`. The height is relative to that floor. Check whether the objects are meant to be joined. A clear result can miss thin overlaps and does not check the space needed to use an object.
5. Check the plan with `show_view` using `view:"2d",image:true`. Compare a roofed view, a cutaway and relevant details with the source. Report what you could verify, any uncertain measurements, and the changes you recommend. For a review request leave the plan unchanged. If fixes were requested, use `edit_project` and recheck the result.

These checks aid design. Professional review is still needed for construction or compliance.
