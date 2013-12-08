    -linux opengl context; fix windows

    -get graphics working!
      -fix vertex shader un-screenspace transform...
      -translate vertex shaders to GLSL instead of ARB
      -improve fragment shader generation from combiners
      -implement hardware T&L stuff
      -fog
      -texture sampling modes
      -need threaded puller
      -nv2a PIO stuff so xbox-linux boots?
      -fix /all/ the bugs!


    -get audio working!
      -fix how ac97 is wired up?
      -apu dsp
        -"Parthus MediaStream" DSP core (DSP24210/DSP2420?)
          -like Motorola DSP56362 ?
          -not quite, dma stuff different
        -steal mame's interpreter. probably good enough for now
          -email everyone about relicensing -_-

    -chihiro stuff!
      -booting the mbrom currently hangs waiting for apu dsp dma response...
      -try booting a game
        -need to do naomi gdrom/pic decryption stuff...

    -current random bugs!
      -bootup animation multisampling tries to draw from a swizzled framebuffer?
      -always kicked to dashboard since cmos stuff is broken?
      -nv2a context switching race condition

    -fix xpad
    -fatx/xiso virtual block devices
    -connect ACPI,SMC interrupts
    -clean up device initialization
      -everything should go through qdev?
    -load/write eeprom from file

    -get rid of annoying nv2a proxy struct shit