# WebGL2 235K-Particle 15-Bone Anatomical Hand

A zero-dependency, single-file **WebGL2 procedural particle sculpture and hierarchical skeletal animation engine** rendering ~235,000 baked GPU particles (`gl.STATIC_DRAW`) with real-time 15-bone quaternion forward kinematics.

## Features
- **Procedural 3D Anatomical Loft:** Closed 360-degree cross-section lofting forearm, wrist pinch, palmar transverse arch, thenar/hypothenar cushions, palmar creases, extensor tendons, and almond fingernails into a single static VBO.
- **15-Bone Hierarchical Quaternion Rig:** 5 digits x 3 rigid phalanx links (`MCP -> PIP -> DIP` & `CMC -> MCP -> IP`) with overlapping hemispherical joint sockets, parent-child quaternion chaining (`qWorld = qMul(qParent, qLocal)`), and damped spring extension physics.
- **High-FPS Mobile & Desktop GPU Pipeline:** Clamped point-sprite pixel sizing and static vertex buffers keep frame rates smooth across mobile and desktop GPUs.

## Controls
- **Left-Click + Drag:** 360-degree 3D Orbit (`Yaw` & `Pitch`)
- **Scroll Wheel:** Zoom (`0.45x` - `2.40x`)
- **Right-Click / Shift + Drag:** Pan
- **Space / R / Double-Click / Replay Open:** Replay the closed-fist-to-open-hand skeletal unfurl animation

## Quick Start
Serve locally with Python or open `index.html` in any WebGL2-capable browser:

    python3 -m http.server 8080
