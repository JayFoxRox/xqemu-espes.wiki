## Currently working on:

###\[branch fix-conker\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=fix-conker)
- Remove assertions so conker goes to splash screen [Works]
- Figure out why it hangs in a loop [TODO]

###\[branch xid-sdl\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=xid-sdl)
- 360 Gamepad support for testing [Works]
- Configuration options [TODO]
- Haptic feedback [Done but entirely untested - will only be merged once we use a more recent QEMU with SDL2]

###\[branch polygon-offset\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=polygon-offset)
- Support for Z factor and bias using glPolygonMode [Works, but implementation specific]

###\[branch shadowbuffer\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=shadowbuffer)
- Support for shadow samplers [Done]
- Rewrite the screen- to clip-space logic [Done]
- Z-Clip Min/Max [Done, but untested]
- Fix clipping bugs and perspective correction in games like DoA3 [TODO]
- Cleanup [TODO]

###\[branch shadowbuffer-f24\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=shadowbuffer-f24)
- shadowbuffer base
- Support for F24 depth format [Done, but requires a hack for precision / rounding errors]
- Bit order might be wrong [Won't test]
- Cleanup [TODO]

###\[branch shadowbuffer-f24-clip-control\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=shadowbuffer-f24-clip-control)
- shadowbuffer-f24 base
- Move float targets from [0,1] GL range to [0,depth_limit] xbox range

###\[branch lighting\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=lighting)
- Populate light registers [Done]
- Spotlights
- Point lights
- Directional lights
- Materials
- Specular
- Local-viewer
- Light-ranges

###\[branch window-clip\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=window-clip)
- Fixes the DoA3 character select

###\[branch fast-clear\] ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=fast-clear)
- Faster clear by avoiding framebuffer upload on clear

## Unmaintained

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

###\[branch hacks\] (OUTDATED! REMOVE AFTER CHECK!) ![](https://travis-ci.org/JayFoxRox/xqemu.svg?branch=hacks)
- Some attempts to improve the PSH and get rid of GL3 bugs
- Also where stashed changes go

## Queue:

- Fix clear for non 32-bit framebuffers and almost all zeta buffers [test color clear using JSRF]
- Unify VP / FFP constant space
- Avoid framebuffer flipping
- Point size + params + point smooth
- Better skinning
- Better dirty flag management
- rewrite PSH code to be more like VSH code
- PERF: Write c[] array at once ( https://github.com/espes/xqemu/commit/967feb8c4062f5b418ad694a874673b466d2baa0#commitcomment-12992401 )

## Interesting bugs:

- College Hoops 2K7 sets bump_env_matrix for stage 0 [assertion fails!]
- 187 Ride or Die headlight lighting way too bright
- DoA3 menu chars in wrong place
- Fahrenheit splitscreen scenes are not offset properly (probably surface_x and surface_y related..)
- VP: "MAD R#.x, c[0], c[1]" with R#.x being any normal (not nan or inf) float and c[0] = -inf, c[1] = +inf gives >= 1.0 on xbox, <= 0.0 on emu
- Revolt menu black [NaN attributes, attributes are written to pusher using 0xb00a2 [value pushed is in esi = 0xffc00000 which comes from 0x3a7fa0 which comes from 0x64f364 which is calculated at 0xac8ad]]
- Oddworld: Munch Od. is VERY slow
- Chase: Hollywood Stunt Driver draws ~~on top of Xbox logo~~ some splash screen