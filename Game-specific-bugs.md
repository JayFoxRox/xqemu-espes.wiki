List is obviously incomplete and mainly notes for developers.

# Generic

(Credits to pcmaker for finding those failing assertions!)

```

Antz Extreme Racing
F24 framebuffer...
hw/xbox/nv2a_vsh.c:367	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15



College Hoops 2K7
This problem sucks hard because it has bad code...I have no idea how a real Xbox would react
hw/xbox/nv2a.c:5355	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Crime Life: Gang Wars
Unknown USB packet. Not sure what it could be either - needs testing and more debug output
hw/xbox/xid-sdl.c:342	JayFoxRox	xqemu	xid-sdl	02bcb6b4be978f3a788cfc14b773dd087961a143


Def Jam: Fight For New York
Bad gamecode? Need value and see what real Xbox does...
hw/xbox/nv2a.c:4324	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Die Hard: Vendetta
Blitter operation not NV09F_SET_OPERATION_SRCCOPY
hw/xbox/nv2a.c:3979	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Doom 3 and Knockout Kings 2002
Probably uses quadstrip
hw/xbox/nv2a.c:5126	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


ESPN Winter X-Games Snowboarding 2002
Pusher error, needs more debug output
hw/xbox/nv2a.c:5949	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Jade Empire and Justice League Heroes
Empty draw call - probably missing some sort of vertex setter function
hw/xbox/nv2a.c:5111	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15
hw/xbox/nv2a.c:4848	espes	xqemu	xbox	ce35c5ec0083d0bcb1dda66675021680bce17385


Jurassic Park: Operation Genesis
Missing texmode. Needs more info...
hw/xbox/nv2a_psh.c:639	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Conker: Live & Reloaded and Kameo Elements Of Power
Simply untested
hw/xbox/nv2a.c:5454	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15

```




# Bad shaders

## Unknown

```
Buffy the Vampire Slayer: Chaos Bleeds = Unknown bug
```

## Cast from float to vec3

```
007: Nightfire	                      Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	62bf26537c631b978bfac6e127db9d7c54153d96	                 nv2a: fragment shader compilation failed: 0(46) : error C7011: implicit cast from "float" to "vec3"
Airforce Delta Storm / Deadly Skies	  Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	62bf26537c631b978bfac6e127db9d7c54153d96	          Menu / nv2a: fragment shader compilation failed: 0(48) : error C7011: implicit cast from "float" to "vec3"
Corvette	                            Intro	Shader	JayFoxRox	    xqemu	dsp-and_xx	76c0cf8d8738cc3bbc81af462d41d00899c37922	Loading screen / nv2a: fragment shader compilation failed: 0(48) : error C7011: implicit cast from "float" to "vec3"
International Superstar Soccer 2[EU]	Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	48f36b8f44136ad7026a1da999f604e5b2059151	                 nv2a: fragment shader compilation failed: 0(57) : error C7011: implicit cast from "float" to "vec3"
NASCAR 07	                            Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	bd09a5327fbb10d324bf3b84f0caa26aaed3057d	          Menu / nv2a: fragment shader compilation failed: 0(62) : error C7011: implicit cast from "float" to "vec3"
```

## Cast from vec3 to float

Should have been fixed:

```
Call of Duty 2: Big Red One	    Intro	  Shader	JohnGodgames	xqemu	xid-sdl-win	48f36b8f44136ad7026a1da999f604e5b2059151	          Menu / nv2a: fragment shader compilation failed: 0(48) : error C7623: implicit narrowing of type from "vec3" to "float"
King Arthur	                    Intro 	Shader	JohnGodgames	xqemu	xid-sdl-win	48f36b8f44136ad7026a1da999f604e5b2059151	          Menu / nv2a: fragment shader compilation failed: 0(63) : error C7623: implicit narrowing of type from "vec3" to "float"
Mace Griffin: Bounty Hunter	    Nothing	Shader	JayFoxRox	    xqemu	lighting	  002092c0b3ef0d022df7437f0e8083c1c6c03c15	                "nv2a: fragment shader compilation failed: 0(56) : error C7623: implicit narrowing of type from "vec3" to "float"
Psychonauts	                    Intro	  Shader	JohnGodgames	xqemu	xid-sdl-win	7527139064297278a3277b4131d7d85ad964a5fa	Loading screen / nv2a: fragment shader compilation failed: 0(46) : error C7623: implicit narrowing of type from "vec3" to "float"
```

## Missing newline or something?

```
Dinotopia: The Sunstone Odyssey	Intro	Shader	JayFoxRox	    xqemu	dsp-and_xx	76c0cf8d8738cc3bbc81af462d41d00899c37922	          Menu / nv2a: vertex shader compilation failed: 0(115) : error C0000: syntax error, unexpected reserved word "float", expecting ',' or ';' at token "float"
Pilot Down: Behind Enemy Lines	Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	7527139064297278a3277b4131d7d85ad964a5fa	          Menu / nv2a: vertex shader compilation failed: 0(120) : error C0000: syntax error, unexpected reserved word "float", expecting ',' or ';' at token "float"
Prisoner of War	                Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	48f36b8f44136ad7026a1da999f604e5b2059151	Opening videos / nv2a: vertex shader compilation failed: 0(115) : error C0000: syntax error, unexpected reserved word "float", expecting ',' or ';' at token "float"
Red Faction II	                Intro	Shader	JohnGodgames	xqemu	xid-sdl-win	7527139064297278a3277b4131d7d85ad964a5fa	          Menu / nv2a: vertex shader compilation failed: 0(118) : error C0000: syntax error, unexpected reserved word "float", expecting ','
```


