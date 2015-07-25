## Currently working on:

###\[branch xbox\]
- Combination of below features applied to espes:xbox or just a copy of espes:xbox

###\[branch lighting\]
- Basic Lighting

###\[branch fog\]
- Fog states [Setters ready, fog not implemented]

###\[branch renderstates\]
- Cull face [Done, untested]
- Front-face select [Done, untested]
- Polygon modes [Done, untested]
- Point size + params + point smooth [TODO]

###\[branch hacks\]
- Some attempts to improve the PSH and get rid of GL3 bugs
- Also where stashed changes go

###\[branch window-clip\] (PAUSED!)
- Make Revolt work

###\[branch clear\]
- Fix clear-regions [MASHED: DTS and possibly also Wrecked?]
- Faster clear by avoiding framebuffer upload on clear

###\[branch nv2a-replay\] (PAUSED! OUTDATED!)
- GPU access recording + playback

###\[branch dvdx2\] (PRIVATE!)
- DVD-X2 auth = Needs cleanup and very hacky but works
- DVD-Dumping = work paused

## Queue:

- Better skinning
- Move fixed function to nv2a_vsh.c file or something
- AntiAliasing work
- Better dirty flag management
- rewrite PSH code to be more like VSH code

## Interesting bugs:

- Revolt menu black [NaN attributes, attributes are written to pusher using 0xb00a2 [value pushed is in esi = 0xffc00000 which comes from 0x3a7fa0 which comes from 0x64f364 which is calculated at 0xac8ad]]
- DOA3 has broken texture in menu
- Oddworld: Munch Od. is VERY slow
- Chase: Hollywood Stunt Driver draws on top of Xbox logo