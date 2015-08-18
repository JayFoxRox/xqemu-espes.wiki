## Currently working on:

###\[branch shadowbuffer\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=shadowbuffer)
- Support for shadow samplers [Done]
- Rewrite the screen- to clip-space logic [Done]
- Z-Clip Min/Max [Done, but untested]
- Cleanup [TODO]

###\[branch shadowbuffer-f24\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=shadowbuffer-f24)
- Support for F24 depth format [Done, but requires a hack for precision / rounding errors]
- Bit order might be wrong [Won't test]
- Cleanup [TODO]

###\[branch texgen\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=texgen)
- Fix texgen reflections for EYE_LINEAR [Done but untested]
- Fix texgen reflections for OBJECT_LINEAR [Done but untested]
- Fix texgen reflections for SPHERE_MAP [Done but untested]
- Fix texgen reflections for REFLECTION_MAP [Done but untested]
- Fix texgen reflections for NORMAL_MAP [Done]

###\[branch lighting\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=lighting)
- Populate light registers [Done]
- Spotlights
- Point lights
- Directional lights
- Materials
- Specular
- Local-viewer
- Light-ranges

###\[branch fog\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=fog)
- Fog states [done]
- VP and FFP Linear fog [done]
- EXP, EXP2, RADIAL etc still not tested! [TODO]

###\[branch renderstates\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=renderstates)
- Cull face [Done]
- Front-face select [Done]
- Polygon modes [Done, Point mode untested]

###\[branch hacks\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=hacks)
- Some attempts to improve the PSH and get rid of GL3 bugs
- Also where stashed changes go

###\[branch window-clip\] (PAUSED!) ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=window-clip)
- Make Revolt work

###\[branch clear\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=clear)
- Fix clear-regions [MASHED: DTS and possibly also Wrecked?]
- Faster clear by avoiding framebuffer upload on clear

###\[branch travis-ci\] (PAUSED!) ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=travis-ci)
- Travis-CI linux (gcc/clang) support [Done]
- Travis-CI windows (mingw) support [Done]
- Travis-CI osx support [probably later]
- Config cleanup [TODO]
- Deployment [TODO]

###\[branch nv2a-replay\] (PAUSED! OUTDATED!) ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=nv2a-replay)
- GPU access recording + playback

###\[branch dvdx2\] (PRIVATE!) ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=dvdx2)
- DVD-X2 auth = Needs cleanup and very hacky but works
- DVD-Dumping = work paused

## Queue:

- Point size + params + point smooth
- Better skinning
- Move fixed function to nv2a_vsh.c file or something
- Better dirty flag management
- rewrite PSH code to be more like VSH code

## Interesting bugs:

- VP: "MAD R#.x, c[0], c[1]" with R#.x being any normal (not nan or inf) float and c[0] = -inf, c[1] = +inf gives >= 1.0 on xbox, <= 0.0 on emu
- Revolt menu black [NaN attributes, attributes are written to pusher using 0xb00a2 [value pushed is in esi = 0xffc00000 which comes from 0x3a7fa0 which comes from 0x64f364 which is calculated at 0xac8ad]]
- Oddworld: Munch Od. is VERY slow
- Chase: Hollywood Stunt Driver draws ~~on top of Xbox logo~~ some splash screen