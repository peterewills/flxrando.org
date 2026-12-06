---
name: rwgps-brevet-routes
description: Build or revise a brevet route on Ride with GPS through its API (upload a TCX with cues), and format controls and cues the way RUSA's Brevet Routes Committee approves them. Use when creating, reformatting or reviewing a brevet route for the Finger Lakes Randonneurs or RUSA submission. Not for permanents, which have different rules.
---

# Building brevet routes on Ride with GPS

Preview before uploading: show the control cues, the cues being dropped and the title, and wait for a go-ahead. The API cannot edit cues after upload, so a bad upload means a second route.

## API

- Credentials: `~/.config/flxrando/rwgps.env` (`RWGPS_API_KEY`, `RWGPS_API_SECRET`, `RWGPS_AUTH_TOKEN`). Source it, never print values. Send as headers `x-rwgps-api-key` and `x-rwgps-auth-token`.
- Spec: `https://ridewithgps.com/api/v1/openapi.yaml` (human docs at `/api/v1/doc`). Read it before assuming an endpoint exists; an older note here wrongly said there was no update endpoint.
- Read a public route without auth: `GET https://ridewithgps.com/routes/<id>.json` returns `track_points` (x lng, y lat, e, d meters), `course_points` (x, y, d meters, t type, n note text, `description` with the Cue Wizard tags; read both, the tags are easy to miss), `points_of_interest` (name, lat, lng, poi_type 31 = control, 13 = food, 37 = caution, 15 = restroom).
- Export with cues: `GET /api/v1/routes/<id>.tcx` (auth). The `.gpx` export is track only and the unauthenticated `.gpx` URL returns an HTML login page.
- Create: `POST /api/v1/routes.json`, multipart with `file` (GPX, TCX, KML or FIT), `name`, `description`. Returns a task (202). Poll `GET /api/v1/tasks/<id>.json` every few seconds until `status` is `completed`; `items[0].item_id` is the new route. Visibility follows the account default and cannot be set here.
- Update: `PUT /api/v1/routes/<id>.json` with `{"route": {...}}` changes only `name`, `description` (16,000 characters), `visibility`, `activity_types`, `archived`. It cannot change the track or cues.
- Also exists: `DELETE /api/v1/routes/<id>.json`, `POST .../copy.json` (keeps cues and POIs, name only changes). The `points_of_interest` endpoints are for organization accounts; this account is personal.
- Descriptions over about 200 characters were truncated on an upload in October 2026. Keep upload descriptions short, then `PUT` the full text if needed.

## Building the upload: TCX with course points

Use TCX, because it carries cues; GPX carries none and the cues are the point.

- Take the track from the source route's `track_points` (full resolution, same distances). Give each trackpoint a monotonic `Time` (distance / 5 m/s from a fixed start), `AltitudeMeters` and `DistanceMeters`.
- One `CoursePoint` per cue: `Name` (first 10 characters of the text), `Time` and `Position` copied from the nearest trackpoint, `PointType`, `Notes` (the full cue text, newlines allowed).
- `PointType` is lossy: Slight/Sharp Left/Right become `Left`/`Right`; `Control` becomes `Generic`; use `Danger` and `Food` where they apply; U-turns go in as `Generic`. The cue text still says "keep right" and so on.
- Does not survive the upload: the cue `description` (so the Cue Wizard tags below are empty), POIs (the route has 0), and the Control, Slight and Sharp cue types. A TCX can set only the note. The API cannot edit cues afterwards, so add the tags, control types and POIs in the RWGPS cue editor, and give the user the exact text to paste.
- Read the route back (`GET /routes/<id>.json`) and compare cue count, control cue text, distance and elevation to the preview. Report anything lost.
- Reference implementation from the Rochester to NYC 600k build: take the source cues, drop `Control` cues and redundant straights, insert control and leaving cues at the control's snapped distance, sort by `(distance, order)`.

## Brevet format (RUSA Brevet Routes Committee)

Sources: brevet #3835 Letchworth-Conesus (approved Jul 2026, reviewer Brian McGuire; RWGPS 55914571) and the Lap of Rochester brevet 3810 (RWGPS 55626563), which Pete Dusel said was approved first try. Permanents follow different rules (see the end).

### Controls

- Each control is a cue of type Control with Cue Wizard tags in its description (next subsection). Both approved brevets also have a POI of type `control` per control, named for the landmark and not added to the cue sheet. Only the perm reviewers explicitly required POIs; for brevets it is unconfirmed, but cheap.
- Number controls 1..N in route order with no gaps. The start is Control 1 and the finish is the last number.
- Cue text, one blank line between parts:

```
Control 3 (Info) Sanford Town Hall

Open +8:12, close +18:16

91 Second St, Deposit NY
```

- Start and finish: `Control 1: Start (Staffed)` and `Control 7: Finish. (Info)`. Tags used: `(Info)`, `(Staffed)`, `(Receipt)`.
- Info controls give no question or answer anywhere in the route. Just say Info. The question is revealed at the start.
- Give a full street address. "Corner of X and Y streets" is acceptable. ZIP code is not required.
- Open and close times are optional but wanted: relative to the start (`+H:MM`), on every control, and always on the finish.
- After every control except the finish, a separate leaving cue at the same mile: `Leaving control, turn left onto River Rd` or `Leaving control, continue on Park Rd`. If the next turn is more than about 50 m past the control, use `continue on <road>` and keep the turn as its own cue.

### Cue Wizard tags (the cue `description` field)

Brevet #3835 follows the randonneuring.org Cue Wizard markup (docs: `https://randonneuring.org/about/cue_wizard`). Each Control cue's description holds one tag per line, lowercase, separate from the note:

```
#name=Fowlerville
#style=info
#question=TBD
#address=2204 River Rd, Caledonia NY 14423
```

- Required: `#name`, `#address`, `#style`. `#style` is one of staffed, overnight, merchant, open, info, photo, postcard. A receipt control is `merchant`.
- `#question` is required for info controls; the approved route uses `TBD`, since the real question is revealed at the start. `#photo` is required for photo controls.
- Optional: `#timed=no`, `#phone`, `#comment`, `#tzname`.
- Start and finish are recognized by position (a Control cue in the first or last km). #3835 uses `#name=Start` and `#name=Finish`, both `#style=staffed`.
- Cue Wizard computes control times itself. The `Open +H:MM, close +H:MM` text in the note is a courtesy (#3835 has it on start and finish only).
- Preferred shape for each control is a triplet: an entering direction cue, the Control cue, a leaving direction cue. Start and finish need two. #3835 has only the control and the leaving cue and was approved.
- Cue Wizard abbreviates notes automatically ("Turn right onto" becomes "R"), so leave RWGPS's generated turn notes alone and put extra information at the end of a note.

### Times

- Opening: 34 km/h to 200 km, 32 to 400 km, 30 to 600 km, 28 to 1000 km.
- Closing: 15 km/h to 600 km, 11.428 km/h for 600 to 1000 km, 13.333 for 1000 to 1200 km. For control distances up to 60 km, close = d/20 + 1 hour. Start closes at +1:00.
- The finish uses the nominal distance, not the route length: 200k closes +13:30, 300k +20:00, 400k +27:00, 600k +40:00. The 200k open time at the finish is +5:53.
- Gravel extends limits only under RUSA's gravel rules (Kassen timer, `rusa.jkassen.org/time/`). Brevets run as ACP events do not use them. #3835 was approved with gravel times (+14:01) and Pete said it should be 13:30.
- Round distances to whole km before computing.

### Other cues

- Add Danger cues for railroad crossings (`Cross diagonal railroad tracks!`, `RR tracks`), metal-deck bridges, rough roads. Reviewers found missing crossings on #3835 by checking OSM.
- Add Food cues with name and address, and note 24-hour places.
- Turn cues: `Turn right onto Moore Rd`. Add the route number when helpful: `NY-19A/NY-436`.
- Keep a straight cue only when it adds information: the road name changes, or a roundabout exit. Drop `Continue onto X` when X is the road already named. Reviewers add `Continue onto X` themselves at name changes.
- Fix cues that are too short or vague ("towards xxx", "to remain on path").
- Where a path crosses a road, one cue is preferred to two: `Follow crosswalk across Main St onto Erie Canalway Trail`.
- Title: the route name; RUSA adds its own prefix. The description is rider-facing: surface, tire width, gearing, hazards.

## Permanents differ

Not for brevets: perms omit open/close times, use `photo of <thing>` controls, and consider `(open)` redundant. For perms, Crista Borras allows `Continue on X` folded into the control cue when straight and wants a separate cue when turning. Dave Thompson says either place is fine.

## Checklist before upload

- Controls renumbered, tagged, addressed, timed, each with a leaving cue.
- Each Control cue's description has `#name`, `#style`, `#address` (and `#question` for info). Compare against #3835's `course_points[].description`, not just the notes.
- Redundant straights dropped, danger and food cues added or listed as TODO in the description.
- Preview shown and approved.
- Read back after upload; list what was lost; note the new route ID and whether the old draft should be deleted.
