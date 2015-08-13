https://github.com/espes/xqemu/wiki/TODO

Here is what I can currently think of that is not being worked on or hasn't had any [known] progress lately:

- Infrastructure
  - Compatibility List
  - PR
  - Automated testing
  - Automated deployment
- OpenXDK
  - Pushbuffer support so we can test more easily
- Gamepad emulation
  - Analog controls missing
  - No easy way to connect 360 gamepad
  - Emulation of dancepads etc.
- Windows port
- Virtual FATX device [ask @JayFoxRox first! Completed for QEMU 2.0 in late 2014]
- DVD Authentication [Ask @JayFoxRox first! Work done in early 2015]
- Bootrom HLE [Ask @JayFoxRox first! Work done in mid 2014]
- Kernel HLE [Ask @JayFoxRox first! Work done in mid 2015]
- Hardware variations:
  - Xbox 1.1 and later support
  - Xbox Alpha support
- Xbox GPU
  - Use proper memory for vertex contants
  - Stateshader
  - Performance optimizations
  - PIO Mode for xbox linux
  - Skinning modes
  - Patch-Surfaces
  - Fix register addressing
  - Verify vertex-program instructions
  - Verify combiners
  - Test and emulate behaviour in case of invalid states
- Xbox Audio
- Xbox Networking [Ask @grovespaz (lufix on irc) first! He started work on it mid 2015]
- Code cleanup
  - Rename functions and reorganize NV2A file structure
- Savestates