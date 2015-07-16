Currently working on:

[branch texture-modes]
- Texture addressing = Done and working
- Alphakill (Texture clipping) = Done but untested
- Texkill (Shader clipping) = Done and working
- Texgen = Done and working for FFP [missing 2 modes, can be done later]
- Texture matrices = Done for FFP only
- Skinning = Not sure about invViewport, partially done
- Texture modes (Dotmapping + Bumpmapping) = Almost complete

[branch dvdx2]
- DVD-X2 auth = Needs cleanup and very hacky but works
- DVD-Dumping = work paused

Queue:

- Move fixed function to nv2a_vsh.c file or something
- proper inline buffers to fix Halo
- Fix clear-regions
- AntiAliasing work
- Better dirty flag management
- rewrite PSH code to be more like VSH code