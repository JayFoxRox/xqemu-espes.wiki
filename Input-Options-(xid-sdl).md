# XID-SDL Driver

You can use `-device usb-xbox-gamepad-sdl,device='<name>',bus=usb-bus.0,port=3.2` to use your Xbox 360 controller as input option. `<name>` is the name of your input device. It's commonly `'Controller (XBOX 360 For Windows)'` on Windows and `'Microsoft X-Box 360 pad'` on Linux.
To find out the name of your device simply leave out the `,device=<name>` part and check the output.

This is a temporary solution. Later versions will support mapping buttons and keys however you like.
The button mapping might change again for the Black and White button until then.

It's not possible to address different host input devices with the same name. So this will currently only work for singleplayer.

## Force-Feedback

There is no force feedback support yet