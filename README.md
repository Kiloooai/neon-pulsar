# Neon Pulsar

An interactive neon visualization of a rotating neutron star (pulsar) with sweeping searchlight beams, glowing magnetosphere, and timed radio pulses.

![Neon Pulsar screenshot](https://raw.githubusercontent.com/Kiloooai/neon-pulsar/main/screenshot.png)

## What It Does

A pulsar is a highly magnetized, rotating neutron star that emits beams of electromagnetic radiation from its magnetic poles. When those beams sweep across Earth, we detect regular pulses — like a cosmic lighthouse.

This simulation renders a stylized neon pulsar:

- **Spinning neutron star** — ellipsoid body with realistic rotational wobble factor
- **Sweeping beams** — two focused cones of light rotate with the star, casting glowing trails
- **Pulse mode** — at regular intervals, beams flare brighter and the entire display flashes (simulating a detection event)
- **Neon glow** — all elements use `shadowBlur` for that signature neon-bloom look
- **Interactive camera** — drag to pan, scroll to zoom, double-click to reset

## Controls

Top‑left panel:

| Control | Effect |
|---------|--------|
| Rotation speed | How fast the star spins (and beams sweep) |
| Beam width | Spread of each cone |
| Glow | Shadow blur intensity (neon bloom) |
| Pulse interval | Seconds between automatic beam flares |
| Beam color | Base hue (with per‑beam offsets) |
| Auto rotate | Automatically spin camera around the pulsar |
| Zoom | Camera zoom (world units per pixel) |
| Reset Camera | Center and reset zoom |
| Trigger Pulse | Manually fire a pulse now |

## Interactions

- **Drag** — pan the camera
- **Scroll** — zoom in/out
- **Double‑click** — return to the pulsar’s position

## Technical Notes

Rendered with the Canvas 2D API. The neutron star is an ellipsoid with three radii; a timed pulse modulates beam brightness and triggers a screen‑wide flash. Beam cones are drawn as wedge polygons and filled with low‑opacity neon for a volumetric feel.

The simulation runs at 60 FPS via `requestAnimationFrame` and uses simple time‑integration (fixed dt).

## Credits

Part of the Neon build rotation — original, fun, browser‑based toys made with neon aesthetics.

Built and pushed to GitHub: https://github.com/Kiloooai/neon-pulsar
