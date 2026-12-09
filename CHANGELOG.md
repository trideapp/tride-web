# Changelog

## v0.24.0 — 2026-12-09

- Fixed: a skinned mesh whose joint indices name a bone its skin does not have is drawn unbent, with a one-time notice naming the joint, instead of being bent by a bone nothing sets (zero on the web, whatever the GPU left on Metal and Vulkan). Such a file opens with the problem in its list of damaged parts; files without such indices load as before.
- Graph materials exported by this release declare `doubleSided : false` where they declared `culling : back`: back faces are culled as before, and Filament builds the package with the double-sided capability a live double-sided change needs. Their package hashes change, so a scene exported again carries new packages and the shader comparison of this release lists most graph shaders as changed for this line alone; a scene saved earlier keeps its own packages and draws as it did.
- Fixed: a disposed scene engine now frees the glTF material shaders it loaded; about 2 MB of WebAssembly memory stayed behind for each engine that had drawn a glTF material.
- Fixed: a picture on a generated mesh or under a node material now wraps each axis as its glTF sampler says (clamped or mirrored on T no longer repeats), and two materials sharing one picture with different samplers each keep their own.
- Changed: a write of a material's attenuation colour or distance to a built-in look is now reported as not drawn, as iOS and Android report it; it was accepted before and changed nothing on screen. A glTF material's volume absorption is drawn as before.
- Fixed: morph weights on a skinned mesh with more joints than one draw can hold now move every part of it, not only the first.
- Fixed: an animated or bound palette colour now recolours the pulses of a generated trunk that have no material of their own on the frame it is written, together with the trunk.
- Fixed: a scene-mesh material whose maps read the second UV set alone now samples that set, not the first.
- Cloners with a Curl field build their paths four clones at a time on WebAssembly SIMD lanes, with the same numbers bit for bit.
- Changed: a bindings graph that reads one angle of a node's rotation (X, Y or Z) gets the angle the node shows: its entered angles while they still give its pose, otherwise the angles nearest to them, or nearest zero for a node without entered angles (Y 120 reads 120, not 60 with X and Z at 180). A write of one rotation axis after a whole-rotation write keeps the other two axes nearest the angles they held, not nearest zero. A scene that relied on the old readings can move differently.
- Fixed: each module frame of a generated plant's geometry (`frames`) now carries `stretch`, the per-axis size of `K(sx, sy, sz)` on top of `scale`; a transform built from the frame used to leave it out. The module matrices (`moduleTransforms`) already had it.
- Each module frame of a generated plant's geometry (`frames`) carries `flow` (`{ distance, route }`): how far along the plant the module is attached and its route interval, the same coordinates the trunk's pulses travel by, so a host can light a leaf when a pulse passes.
