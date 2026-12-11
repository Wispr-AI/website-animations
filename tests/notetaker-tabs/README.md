# Notetaker tabs validation

No test runner installation is required. From the repository root, check browser-script syntax with:

```sh
node --check animations/notetaker-tabs/notetaker-tabs.js
```

For behavioral changes or the first hosted deployment, use the Webflow test page:

- First pair visible on arrival; centered image and right-anchored copy.
- Click every tab forward/back; one selected image/copy; indicator follows.
- Scroll through tab boundaries and beyond the section; pin releases.
- Arrow keys/Home/End/Enter/Space navigate correctly.
- Melt appears when supported; actual images remain after transition.
- Three SVG waves draw/retract; final tabs without a wave retract all waves.
- Resize desktop→tablet/phone→desktop; no duplicate pins/canvases or hidden mobile copy.
- Mobile images appear before matching copy; no horizontal overflow.
- Check reduced motion and image fallback when making relevant changes.
- When modifying count handling, exercise matching3/4/5-tab markup.
- After switching to hosting, repeat a short smoke test with Live Server off and check browser errors.

Historical Python fixtures and downloaded assets remain in ignored `.local/context/tests` and `.local/context/reference`. They record earlier stages, may contain obsolete simulated styles, and are not the current production-layout authority. Current layout lives in Webflow.

## Mixed image/animation regression checks

- Image-only sections: all tabs, keyboard navigation and image melts retain their behavior.
- Managed `.wm3_ui` or `[data-nt-animation]` embed: inactive CSS animations are removed, not merely hidden; re-entry creates a new timeline from the beginning.
- Desktop transitions involving a centered Cover background melt that background, then start the live embed. Static-to-static melts still work.
- Mobile: scroll the embed into view, out, and back; verify restart, all image/copy pairs remain visible, and no pin/canvas exists.
- Cross 992px in both directions; reload the controller; verify only one owned stylesheet, pin and canvas on desktop and restored owned attributes on destroy.
- Without WebGL or a loadable texture, panels remain usable through fades and embed playback still works.
- Reduced-motion controller branch: no melt and no playback attributes imposed on the embed's authored static fallback.

## MCP player regression checks

- Desktop: select `.wrk_ui`, leave mid-sequence, confirm panel `data-play="off"` and the player's `is-paused` state. Its word/item progression must stop while hidden.
- Return after at least 600ms: verify the waiting/entrance state and a new sequence, rather than the previous result. Brief departures retain the embed's existing resume behavior.
- MCP transitions remain fades; image-to-image melts and `.wm3_ui` reset still work.
- Mobile: panel is enabled, offscreen pause/replay remains controlled by the embedded player.
- Cross 992px both ways and destroy/reinitialize: no stale panel attributes or duplicate controllers. Restore a pre-existing panel `data-play` value exactly.
