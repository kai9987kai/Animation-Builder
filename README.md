# Animation Builder V5 — Film Studio

Create 2D animations in your browser, combine scenes into a film and export the result as a WebM video or animated PNG. The editor, artwork and example scenes are built into [index.html](./index.html). You can work offline with embedded assets.

## Try the seven-second film

1. Open [index.html](./index.html) on GitHub, choose **Download raw file**, then open the downloaded file in a desktop browser. No installation, build step or server is required.
2. Under **Create → Scenes**, choose **Two-shot example · Day to night**. This replaces the current project, so export any work you want to keep first.
3. Select **Play film**. Scrub through the transition from the sunrise balloon flight to the lighthouse at night.
4. Close the preview and open **Film**. Select the first shot, change **Transition out** from **Dissolve** to **Wipe left**, then play it again.

Each shot lasts four seconds. The one-second overlap makes the finished film seven seconds long.

## Animate your first layer

1. Choose **Create → Starter square** to replace the current shot, or add a shape to the existing scene.
2. Drag the shape to its starting position and click **Add keyframe**.
3. Move it across the stage. Under **Edit**, change its rotation, size or colour, then click **Add keyframe** again.
4. Select **Play active**. Drag the second diamond on the timeline to change when the shape arrives.

| Playback control | What it shows |
| --- | --- |
| **Play active** | The selected layer’s animation |
| **Preview all** | The visible animated layers in the current scene, using their original timing |
| **Play film** | The storyboard in sequence, including shot timing, transitions and film camera moves |

## Editing tools

| Panel | What you can do |
| --- | --- |
| **Create** | Add shapes, text, emoji and images. Embed a local image, draw freehand or start with an illustrated scene. |
| **Edit** | Adjust position, size, rotation, scale, colour, opacity and borders. Align, flip, duplicate, lock, hide and reorder layers. |
| **Motion** | Draw paths, edit timing curves, reuse movement, stagger tracks and generate keyframes with presets such as Bounce, Orbit and Pulse. |
| **Film** | Arrange shots by thumbnail, set durations and transitions, and animate the camera towards a focal point. |
| **Project** | Set the stage size, background, grid, frame rate and playback mode. Save, import and export projects or render finished work. |

### Keyframes and motion

- **Retime a track** by dragging its first diamond to change the layer delay. Drag an interior diamond to retime that pose while keeping the following key fixed. The **Speed** field measures seconds to reach the destination key.
- **Revise a pose** by selecting its diamond, changing the shape and choosing **Edit keys → Update selected**. To insert a pose between keys, leave at least 0.1 seconds on either side.
- **Draw a path** under **Motion → Draw motion**. Trace a stroke on the stage, then use **Edit points** to move individual positions. Drawing a new path replaces the selected layer’s keys. Undo restores the previous track.
- **Control acceleration** under **Motion → Timing curve**. Select a destination key, drag the orange Bézier handles and apply the curve to that key or the whole track. Use **Hold** for an abrupt change at the next key.
- **Reuse motion** by copying a source track, selecting another unlocked layer and pasting. The target keeps its artwork. You can mirror horizontal travel, scale the distance and duration, or include relative rotation and scale.

### Storyboard and camera

Use **Film → Blank shot** to add a scene, or duplicate a shot and edit the copy. **Earlier** and **Later** change the order. **Append a scene from JSON** adds the file’s active scene to the current film. **Project → Import JSON** opens the entire saved project.

A **Film length** of zero uses the scene’s original duration, or two seconds for a still. Set a different length to retime the shot in the film while preserving its editable keyframes.

Choose **Cut**, **Dissolve**, **Wipe left**, **Push left** or **Dip to black** on the outgoing shot. Overlap is capped at half the duration of each adjoining shot. Use **Start zoom**, **End zoom** and **Focus X/Y** to direct the film camera. The stage’s camera shake and pulse are preview effects.

## Save and export

**Export JSON to keep an editable copy.** Save and autosave use browser storage, which can be cleared or fill up. V5 has separate save slots and reads V3 and V4 project JSON. If an older draft does not appear, export JSON from the previous editor and import it into V5.

| Format | What you get |
| --- | --- |
| JSON | Editable project with layers, keys, drawings, shots and film settings |
| WebM | Silent VP8 video of the current scene or whole film |
| Animated PNG | Looping animation with optional transparency |
| PNG | Still image of the current pose with optional transparency |
| SVG | Current scene with vector shapes, text, image references and a raster layer for freehand drawing |
| Sprite sheet | Horizontal strip of 3–16 frames from the current scene |

For the complete sequence, choose **Film → Render film** or set **Project → Render range** to **Whole film**. The first shot sets the output dimensions. Shots with other aspect ratios fit inside that frame. Select the output scale and frame rate, then optionally enable three- or five-sample motion blur.

### Browser and export tips

- **WebM unavailable?** Video export requires WebCodecs with VP8 encoding. Try a current Chromium browser or use animated PNG.
- **Missing image?** Remote hosts may restrict canvas access. Embed a local PNG, JPEG, WebP or GIF for a portable project.
- **Render too large?** Lower the output scale or frame rate. APNG supports up to 900 frames and WebM up to 5,400, subject to pixel, memory and file-size limits.
- **Short tracks finish early?** They hold their final pose. Enable **Stretch each track to fill sprite sheet** to spread each layer’s motion across the full strip.

## Keyboard shortcuts

Use **Cmd** in place of **Ctrl** on macOS. Click the stage first when editing a text or number field.

| Shortcut | Action |
| --- | --- |
| Space | Play or pause from the stage |
| Ctrl+S | Save locally |
| Ctrl+D | Duplicate the selected shape |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Arrow keys | Nudge by one pixel |
| Shift + Arrow keys | Nudge by ten pixels |
| Delete / Backspace | Remove the selected shape |
| Escape | Exit path editing or close the film preview |

## Licence

[MIT License](./LICENSE) · Copyright © 2026 Kai Piper
