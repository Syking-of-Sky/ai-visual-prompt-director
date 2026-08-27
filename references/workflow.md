# Image-to-Video Workflow

This reference describes the handoff between the V6 image branch and the video branch of `ai-video-prompt-director`.

## Stage 1: Establish the image anchor

Use `image-prompt-v6.md` to create or edit the reference image. Extract identity, silhouette, face, hair, costume construction, accessories, props, palette, lighting direction, and background anchors. Keep the positive operation more prominent than the negative constraints.

The resulting image is the visual source of truth for Stage 2. If the image is a turnaround, treat its front, side, and back views as one subject.

## Stage 2: Plan motion from the anchor

Use the video output schema in `SKILL.md`. Preserve the image anchor in every shot and describe only observable changes: pose, gaze, expression, limb direction, camera path, environmental motion, and motivated lighting changes.

Split complex movement into setup, development, completion, and settle. Keep subject motion separate from camera motion. Explain how each shot hands a pose, gaze, direction, prop, or light state to the next shot.

## Handoff checklist

- The video prompt names the image as the primary reference source.
- The subject identity and design details are not re-invented between stages.
- New props or costume changes have an on-screen cause and a time range.
- The final shot resolves into a held pose or a clear visual lockup.
- Audio events are synchronized to the visible action.
