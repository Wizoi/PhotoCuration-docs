---
title: How it curates each event type
---

*Applies to version 0.5.*

When you run **Curate this folder...**, you pick an event type. Every type follows the same
basic steps, and each one changes a few rules to suit how that kind of event is photographed.

## What every event type does

1. **Groups the shoot into moments.** Frames taken a second or two apart that look alike are
   one moment, such as a burst. Curate keeps the best frame of each moment, not every frame.
2. **Throws out the clear misses.** It drops frames with closed eyes, motion blur or missed
   focus, and frames too dark or too bright to save. "Soft" is judged against the sharpest frame
   of the same moment, so a dark gym isn't held to a sunny-field standard.
3. **Scores what's left.** The score adds up:
   - sharpness, above all on the main person;
   - faces and eyes: visible, open and in focus;
   - expression, such as a smile or an effortful face;
   - light on the subject: harsh shadows or a face in a spotlight count against it;
   - composition: a busy background, a pole "growing" out of someone's head, or a blurry
     person crowding the subject all lower the score;
   - overall look, from an image model that rates how pleasing a photo is.
4. **Avoids near-duplicates.** If the same person strikes the same pose again later in the event,
   only the better frame is kept, even if they're an hour apart.
5. **Makes sure everyone is in it** (event types that follow individuals). If someone has no
   pick yet, Curate adds their best frame, even from a moment that's weaker for everyone else.
6. **Crops and edits each pick.** Crops follow your usual framing. Exposure, contrast, white
   balance and noise reduction are worked out from each photo's own light, not a blanket preset.
   **Edit > Undo** takes the whole run back.

Every pick gets a plain-English reason. Choose the **PhotoCuration** preset in the Metadata
panel to see it. Photos that weren't picked go into "Why not picked" collections, sorted by
reason.

## Event types

### Running (road races, parkrun)
Looks at each runner on their own: a good stride, arm movement and expression, against a calm
background. Each runner gets one strong frame at each point on the course, cropped to that
runner. Spectators are skipped. Crowded starts get a few extra picks, with crops to the
strongest little group rather than the whole crowd. Dark clothing gets its shadows lifted.

### Cross country
Like Running, with a slightly lower keep rate. Light and backgrounds change more on a course
through fields and trees, so the overall look of the photo counts for more.

### Track
Moments are short (about one second), so sharpness comes first, then stride. Each athlete is
covered, and spectators are skipped.

### Ballet / stage dance
Judges the **group as a whole**: how well the dancers are together and how the frame looks.
Group shots are kept, not cropped to one dancer, and crops are portrait (2:3). The stage-light
edit is used.

### Hip-hop / dance
Also judges the group as a whole. Arm gestures and smiles count, and a little motion blur in fast
moves is allowed.

### Orchestra
Players barely move, so time matters less: Curate keeps each player's **best pose across the
whole concert**, and drops the same pose taken later or earlier. A sharp, unblocked face matters
most. Closed eyes are not counted as a blink, because musicians often play with their eyes closed.
Stage light is evened out from frame to frame, so a series doesn't flicker in brightness or color.
Posed groups after the concert, in room light, get a brighter, less magenta edit.

### Concert / band
Like Orchestra, for band and jazz concerts. A soloist can come back for a second pick.

### Marching band (field shows, parades)
Many people moving outdoors in each frame; Curate aims for a good frame of each person. A
night shoot under stadium or street lights is edited like stage light.

### Drama / musical
Stage shows and rehearsals. Judges the scene as a group, but crops to the action, because a
stage scene usually has more around it than you want. Eyes and expression matter (actors), and
the stage look is light-touch with no vignette.

### Other event
General quality only: sharp, well exposed, eyes open, and about one pick per moment.

## Make it pick like you

After a run, change any flag or star you disagree with, and edit a few photos the way you like
them. Then choose **Teach from my changes...**. It learns separately for each event type, and
keeps what it learned only if it does at least as well on photos it hasn't seen.
