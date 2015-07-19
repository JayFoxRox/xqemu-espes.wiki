## Currently working on:

###\[branch xbox\]
- Combination of below features applied to espes:xbox or just a copy of espes:xbox

###\[branch inline-buffer\]
- proper inline buffers to fix Halo [Done]
- short types [Untested]

###\[branch lighting\]
- Basic Lighting

###\[branch renderstates\]
- Cull face [Done, untested]
- Front-face select [Done, untested]
- Polygon modes [Done, untested]
- Point size + params + point smooth [TODO]

###\[branch window-clip\]
- Make Revolt work

###\[branch clear\]
- Fix clear-regions [MASHED: DTS and possibly also Wrecked?]

###\[branch hacks\]
- Some attempts to improve the PSH and get rid of GL3 bugs

###\[branch nv2a-replay\] (OUTDATED!)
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