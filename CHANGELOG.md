# Changelog

## v0.22.1 — 2026-12-02

- A `tride-ready` handler now runs after the `inputs` attribute and the calls made before the scene was ready, so a value, `play()` or `pause()` it sets is the last word instead of being overwritten. `reload()` now writes the `inputs` attribute and then the latest values the page set with `setInput` / `setInputs` again; a new `src` gets only the `inputs` attribute, and calls made for the previous `src` while it was loading are dropped with a `tride-problem` instead of reaching the new scene. A kept picture that the next scene has no image input for is now reported with a `tride-problem` instead of being dropped silently. An element under a CSS `transform` (a scaled or moved card, a modal opening with a zoom) now draws at its layout size, as sharp as an unscaled one, and the pointer lands where it points; before, the drawing buffer followed the on-screen box and pointer positions were off by the scale.
