---
name: real-place-build
description: Build a real-world building or street section as a game-ready 3D model that matches real life exactly - survey it from Google Earth 3D / Street View (look only, never save pictures), write a survey report with measured sizes, model it in Blender, photo-match the preview, get the owner's yes, then stage it into the Unreal map build and check it. Use when asked to survey, measure, model, rebuild or add a real building, shop, street, junction or car park to a game map.
---

# Real-place build: survey -> report -> Blender -> owner OK -> Unreal

Turn one real building (or one street section) into a game model that matches real life exactly.
Real measured sizes come first. Generic or OpenStreetMap sizes are only a flagged fallback.
Nothing is finished until the owner says yes.

`workflow.html` (next to this file) shows the whole flow as a clickable diagram.

## Ground rules (apply to every step)

- **Exact match.** Every shape, size, material, colour, door, window and sign comes from the survey.
  Anything you can't measure gets flagged `UNMEASURED`. Never invent things in a real town centre. If you take a liberty, note it.
- **Look only.** Use Google Earth 3D, Maps and Street View to look. **Never save, screenshot into the repo, or
  trace a Google picture** (Google's terms). Write what you saw in words and numbers.
- **One pass.** Survey each building once. One extra targeted look is allowed only if a whole category was
  missed (for example all the wall gear or all the lights).
- **Fix it early.** A mismatch is fixed in Blender, before Unreal. A "no" on a preview costs minutes; a "no"
  after a map build costs hours.
- **Heavy jobs take turns.** Blender renders, Unreal and full checks run one at a time on the PC.
- **Only the owner's yes means done.** Checks passing never means done.

## Step 1 - Check what's already known

Search the look log (`templates/look_index_template.csv` format) for the building, street or keyword before any
new look. Reopen a link only if a picture is truly needed. Repeat looks waste time.

## Step 2 - Survey (one pass, small zoomed looks)

For each look, open the exact view, read it, and log it. Read at least:

- **Footprint and height:** frontage width, depth, number of storeys, parapet height. Measure in Earth 3D;
  cross-check against a known size (a door is about 0.82 m wide and 2.04 m tall; a kerb is about 0.15 m).
- **Roof form:** read it from street level or a tilted view **as well as** from above. Top-down views hide pitched
  roofs behind parapets.
- **Every street face:** wall material and colour, shopfront (mullions, transom, kick panel), doors, upstairs
  windows, parapet and cornice, verandah (posts, fascia, gutter, roof sheet), signs (size and place; the text
  becomes generic), rain goods, wall gear (AC units, fans, lights, CCTV, meter boxes).
- **Ground join:** steps, ramps, and how the building meets the footpath.
- **Night:** which signs and lightboxes glow.
- **Dirt and damage:** stains, rust streaks, chipped paint, graffiti, grime at the base. These go outside and inside.

Log **every look that settles something** as one row: date, building, source (street_view / earth_3d / aerial),
imagery date, lat, lng, heading, pitch, fov, link, what it shows, what was measured. Every building needs at
least one linked street-level row.

## Step 3 - Survey report (the plan)

Fill in `templates/survey_report_template.md` for the building. Every fact names the look row it came from.
The report must have:

- A **size table** with every part. Each row is either measured (with its look), a noted liberty, or `UNMEASURED`.
- **Materials and colours:** real materials, tinted to the measured colour.
- **A room behind every shop window,** fitting the trade (a florist has flowers and buckets; a jeweller has cases).
  Keep it dim and lived in, never glowing. If the real glass is blinded or frosted, match that instead.
- **Dirt in four layers:** base grime, streaks, wear on edges, decals. Put it inside the shops too.
- **Night:** lit signs, window spill, lamps.
- **Budget:** a triangle and material-slot budget for the building.

Done when every item on the report's "ready to model" checklist is ticked.

## Step 4 - Model in Blender

1. Book the PC for the heavy job (Ratbags: `python tools/quiet.py on "<reason>" <min> <owner>`).
2. Build in Blender with the **shared kit** (frozen templates for frames, sills, doors, posts, signs) and the
   **shared tiling materials** plus a small dirt layer. No one-off atlases and no new draw calls.
3. Build everything as **real geometry at real sizes.** Openings are cut into walls with real depth (reveals).
   Signs have 2 cm letters. Frames, sills, doors and posts get small bevels from the kit's bevel helper.
4. Keep to the triangle and slot budget.

## Step 5 - Preview render + photo match

1. Render the Blender preview from the **same angles as the survey looks**, plus a roof view.
2. Compare it face by face with the live views: roof, each street face, fascia, door bays and sign posts.
3. Anything off -> back to Step 4. Repeat until it matches.

## Step 6 - Our checks

- The size check passes: every part matches the size table (Ratbags: `real_sizes.check`).
- The parts list sidecar (`<model>.parts.json`) is written.
- All existing fast checks still pass.

## Step 7 - Owner's OK (the gate)

Send the owner **one sheet**: the preview render beside the real view from the same angle, plus the roof view.
(Describe the real view, or open it live together. Don't paste a saved Google image.)

- **Yes** -> Step 8.
- **No** -> take the notes back to Step 4. Don't stage anything.

## Step 8 - Stage the model

Export the GLB under a **new, unique name**: `<stem>.<tag>_<sha8>.glb` (the first 8 characters of its hash).
**Never overwrite a live file.** It waits in the build queue.

## Step 9 - Build into Unreal (owner's go only)

1. **At most one map build a day,** and only when the owner says go. A second build needs their word.
2. **Scratch dry run first:** run the map build on a scratch copy past every assert, then full fast-check parity.
3. **Real build:** one unattended chain: build, import into Unreal, fast check, day and night shots, and a
   one-file summary (Ratbags: `python tools/daily_build.py --second-build <queue>`).
4. **Check chain + frame-rate gate** (Ratbags: `check_all.py --fps`). A failed check after import rolls the source
   files back -> back to Step 4.

## Step 10 - Unreal shots + owner's verdict

1. Shoot from the set cameras **by day and at night.** Compare with the live views again. This step only
   confirms now; Step 5 should already have found the problems.
2. The owner judges. **Yes** -> Step 11. **Fix** -> the fix list goes back to Step 4.

## Step 11 - Done

- Commit by exact path (`git commit -- <paths>`, never `git commit -a`). Push.
- Add the building to the size check's required list and the "has linked looks" list.
- Update the notes, then hand over: what's staged (with the sha8), what's uncommitted, and what's next.

## Ready-to-show checklist (before the owner sees anything)

- [ ] Everything from the survey is read with its look named, or flagged `UNMEASURED`.
- [ ] Every part is in the size table, or a noted liberty.
- [ ] A room behind every shop window, fitting the trade, dim, dirty and damaged.
- [ ] Dirt in all four layers; the decal list is not empty.
- [ ] Upstairs glass is dark, the verandah underside is plain, gables are open, signs are generic.
- [ ] Day and night shots from every camera.
- [ ] Inside the triangle and slot budget.
