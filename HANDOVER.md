# HANDOVER: Bolero B8 (BOL)
Last step: 000 · not set · repo setup · 2026-12-27

## For you
- In a new chat with this repo connected, type: `ID-A, continue bolero-b8` (your label).
- Push any manual edits, or the AI won't see them.

## For the AI (read first)
You are continuing a Blender vehicle build and have no memory of earlier chats.
1. Read this whole file, then do only **Next task**. Don't rebuild finished parts.
2. Files live in this repo: `blend/`, `patches/`, `previews/`, `references/`, `exports/`. One commit per step, tagged `BOL-N`; steps under review stay on branch `step/N` until approved.
   If you lack the last approved `.blend`, ask for it. If the account label is missing, ask.
3. One step per turn. Deliver files before explaining. Wait for `APPROVE <version>`.
4. Deliver `BOL_N.blend`, `BOL_N_patch.py` and this file, updated (edit, don't rewrite).
5. The patch checks it is on the approved version, backs up what it changes, saves as the next number and never overwrites. A rejected 004 is redone as 004b from 003.
6. Quads, no n-gons; triangles only where flat or hidden. Modifiers stay live.
7. Don't change "Locked" or approved parts unless the user reopens them.
8. Say "unverified" for anything not tested. If you can't run Blender, deliver the patch only.
9. Use the `vehicle-3d-builder` skill if you have it. If not, ask for the newest `_patch.py` and reuse its helper block; change only `build(vb)`, the header and the `vb_run` line (code, new version, base).

## Now
- Approved: none
- In review: none
- Next task: intake and lock

## Next task detail
- Now:
- Build:
- Objects:
- Done when:

## Locked

## Spec
Metres. Front -Y, left +X, up +Z, ground Z=0, centre X=0.

| Dimension | Value | Source (P/M/E) |
|---|---|---|

## Parts
| Section | Object | Size and position | Method | Status |
|---|---|---|---|---|

## Scene notes and manual edits

## Open defects

## Step log
| Ver | Date | ID | Chat | Changed | Status |
|---|---|---|---|---|---|
