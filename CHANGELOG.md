# Changelog

## v0.23.0 — 2026-12-05

- The renderer is Filament 1.81 on every platform. Node materials of a scene exported before this version are drawn plainly (their nearest standard look) until the scene is exported again from the Tride editor of this version; each player says so once per material (`material.package-version`). Scenes without node materials are not affected.
