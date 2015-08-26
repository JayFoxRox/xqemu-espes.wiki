(Credits to pcmaker for finding those failing assertions!)

```

Antz Extreme Racing
F24 framebuffer..
hw/xbox/nv2a_vsh.c:367	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Breakdown
Missing DSP instruction, not sure which one
hw/xbox/dsp/dsp_emu.inl:40	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


College Hoops 2K7
problem sucks hard.. bad code - no idea how xbox would react
hw/xbox/nv2a.c:5355	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Crime Life: Gang Wars
Unknown USB packet. not sure what it could be either - needs testing and more debug output
hw/xbox/xid-sdl.c:342	JayFoxRox	xqemu	xid-sdl	02bcb6b4be978f3a788cfc14b773dd087961a143


Def Jam: Fight for NY
Bad gamecode? Need value and see what xbox does..
hw/xbox/nv2a.c:4324	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Die Hard: Vendetta
blit operation not NV09F_SET_OPERATION_SRCCOPY
hw/xbox/nv2a.c:3979	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Doom 3 + Knockout Kings 2002
Probably uses quadstrip
hw/xbox/nv2a.c:5126	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


ESPN Winter X-Games Snowboarding 2002
Pusher error, needs more debug output.
hw/xbox/nv2a.c:5949	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Jade Empire + Justice League Heroes
Empty draw call - probably missing some sort of vertex setter function
hw/xbox/nv2a.c:5111	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15
hw/xbox/nv2a.c:4848	espes	xqemu	xbox	ce35c5ec0083d0bcb1dda66675021680bce17385


Jurassic Park: Operation Genesis
missing texmode. Needs more info"
hw/xbox/nv2a_psh.c:639	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15


Conker: Live & Reloaded + Kameo Elements of Power
simply untested
hw/xbox/nv2a.c:5454	JayFoxRox	xqemu	lighting	002092c0b3ef0d022df7437f0e8083c1c6c03c15

```