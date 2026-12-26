# Character and Reference Lock

Copyright (c) 2026 Mohammad Shafee.

## Build the sheet before episode one
- Identity: face shape, skin tone, hair style and colour, age look, distinguishing marks.
- Body: height relative to others, build, posture. Heights stay constant across scenes; a character who grows between cuts breaks trust instantly.
- Wardrobe: signature outfit and colours, plus allowed variations. The thumbnail outfit matches the video outfit.
- Never list: what this character never wears, holds, or does — the list that prevents quiet drift into a different person.

## Use references, not re-description
- Keep a small set of approved reference images: front face, three-quarter face, full body, signature outfit.
- Feed the same references into every generation. Re-describing from memory each time guarantees a new face each time.
- Store references in durable project storage with clear names, never in a temporary folder that can be wiped between sessions.
- When the approved look changes, update the sheet and references first, then regenerate; never build a batch on a superseded face.

## Vary everything except identity
- Pose, expression, camera angle, lighting and background change per beat; a repeated pose reads as a slideshow.
- Expressions follow the beat's cause: surprise after the reveal, not before it.
- Background-erased character cutouts, when used, keep clean edges and a believable shadow; a boxed rectangle around the character looks unfinished.

## Frame-by-frame verification
- Check face, hair, height against scene partners, hands, and outfit colours in every clip, at start, middle and end frames.
- A drifted face is regenerated from the locked references. Covering drift with overlays, blur or captions is not a fix.
- One drifted clip in a batch means checking the whole batch; drift usually comes from a wrong reference, which affects neighbours too.

## Checklist
- [ ] Character sheet written, including the never list
- [ ] Same approved references used for every clip
- [ ] Pose and expression vary; identity, height and colours do not
- [ ] Start, middle and end frames checked against the sheet
- [ ] Drifted clips regenerated, never patched over

## Failure handling
- "This doesn't look like me": stop, compare against the sheet side by side, find which attribute moved, regenerate from references.
- Heights inconsistent: add explicit relative-height notes to prompts and verify two-shots first.
- Outfit changes mid-scene: treat wardrobe as identity; lock it per scene in the beat sheet.
