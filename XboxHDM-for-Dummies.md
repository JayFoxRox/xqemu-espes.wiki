This page is what I did to turn a dump of the Xbox Dashboard into a bootable Xbox harddrive image using xboxhdm.
I was using Xbox Dashboard 5960 (Copied from Xbox via FTP) and XboxHDM 1.9 (Downloaded from the Internet).
My copy of XQEMU is a development version from September 5, 2015 based on espes repo.


* Prepare xboxhdm 1.9 by moving dashboard files to `<xboxhdm root dir>/linux/C` [following is to verify your structure; from terminal in `<xboxhdm root dir>`]<br>
 ```
$ tree
.
├── cygwin1.dll
├── HOWTO.TXT
├── linux
│   ├── ABOUT_THIS_CD.txt
│   ├── C
│   │   ├── Audio
│   │   │   ├── AmbientAudio
│   │   │   │   ├── AMB_05_ENGINEROOM_LR.wav
│   │   │   │   ├── AMB_06_COMMUNICATION_LR.wav
│   │   │   │   ├── ...
│   │   │   │   ├── Control Room Loop ver2.wav
│   │   │   │   └── Control Room Loop.wav
│   │   │   ├── MainAudio
│   │   │   │   ├── Global A Button Select.wav
│   │   │   │   ├── Global B Button Back.wav
│   │   │   │   ├── ...
│   │   │   │   ├── Global Progress Bar.wav
│   │   │   │   └── Global Scroll Beep.wav
│   │   │   ├── MemoryAudio
│   │   │   │   ├── Memory Controller Select.wav
│   │   │   │   ├── Memory Games Select.wav
│   │   │   │   └── Memory Memory Slot Select.wav
│   │   │   ├── MusicAudio
│   │   │   │   ├── Games Info Screen In MSurr.wav
│   │   │   │   ├── Games Info Screen In.wav
│   │   │   │   ├── Games Info Screen Out MSurr.wav
│   │   │   │   ├── Games Info Screen Out.wav
│   │   │   │   └── Music CD Select.wav
│   │   │   ├── SettingsAudio
│   │   │   │   ├── Settings Lang SubMenu Sel.wav
│   │   │   │   └── Settings Parent SubMenu Sel.wav
│   │   │   └── TransitionAudio
│   │   │       ├── Games Main Menu In_LR.wav
│   │   │       ├── Games Main Menu Out_LR.wav
│   │   │       ├── ...
│   │   │       ├── Settings Sub Menu In_LR.wav
│   │   │       └── Settings Sub Menu Out_LR.wav
│   │   ├── fonts
│   │   │   ├── XBox Book.xtf
│   │   │   └── Xbox.xtf
│   │   ├── XBox Book.xtf
│   │   ├── xboxdashdata.185ead00
│   │   │   ├── accountselection.xip
│   │   │   ├── default.xip
│   │   │   ├── ...
│   │   │   ├── settings_video.xip
│   │   │   └── waitcursor.xip
│   │   ├── xboxdash.xbe
│   │   ├── Xbox.xtf
│   │   └── xodash
│   │       ├── audio
│   │       │   ├── livenowaudio
│   │       │   │   ├── friend offline.wav
│   │       │   │   ├── friend online.wav
│   │       │   │   ├── friend request.wav
│   │       │   │   └── game invite.wav
│   │       │   └── voicechataudio
│   │       │       ├── voice chat join.wav
│   │       │       └── voice chat leave.wav
│   │       ├── media
│   │       │   ├── content
│   │       │   │   ├── japanese
│   │       │   │   │   ├── coc_jpn.txt
│   │       │   │   │   ├── ximejpm.dic
│   │       │   │   │   └── ximejps.dic
│   │       │   │   ├── savedgame
│   │       │   │   │   ├── saveimage.xbx
│   │       │   │   │   ├── titleimage.xbx
│   │       │   │   │   └── titlemeta.xbx
│   │       │   │   └── tchinese
│   │       │   │       └── twroc.dic
│   │       │   ├── xbg
│   │       │   │   ├── 3_doublebutton.xbg
│   │       │   │   ├── act_accountpin.xbg
│   │       │   │   ├── ...
│   │       │   │   ├── voicechat.xbg
│   │       │   │   └── voicemail.xbg
│   │       │   └── xbx
│   │       │       ├── button.xbx
│   │       │       ├── cellwall.xbx
│   │       │       ├── ......
│   │       │       ├── xboxlogow.xbx
│   │       │       └── xboxlogo.xbx
│   │       ├── update.xbe
│   │       └── xonlinedash.xbe
│   ├── check
│   ├── E
│   ├── eeprom
│   ├── F
│   ├── isolinux
│   │   ├── fatxImage
│   │   ├── FREEBOOT.IMG
│   │   ├── initrd.gz
│   │   ├── isolinux.bin
│   │   ├── isolinux.boot
│   │   ├── isolinux.cfg
│   │   ├── lockImage
│   │   ├── memdisk
│   │   └── message.txt
│   ├── readme.txt
│   └── xbox
│       ├── fatx.raw
│       └── head.raw
├── make-DOS-floppy.bat
├── make-iso-lin.sh
├── make-iso-win.bat
├── mkisofs.exe
├── rawrite.exe
├── ReadMe.txt
└── Tutorial.txt
```

* Create the `linux.iso` [from terminal in `<xboxhdm root dir>`]<br>
 ```
$ ./make-iso-lin.sh 
I: -input-charset not specified, using utf-8 (detected in locale settings)
Size of boot image is 4 sectors -> No emulation
  5.27% done, estimate finish Sat Sep  5 23:31:56 2015
 10.55% done, estimate finish Sat Sep  5 23:31:56 2015
 15.82% done, estimate finish Sat Sep  5 23:31:56 2015
 21.07% done, estimate finish Sat Sep  5 23:31:56 2015
 26.35% done, estimate finish Sat Sep  5 23:31:56 2015
 31.61% done, estimate finish Sat Sep  5 23:31:56 2015
 36.88% done, estimate finish Sat Sep  5 23:31:56 2015
 42.15% done, estimate finish Sat Sep  5 23:31:58 2015
 47.41% done, estimate finish Sat Sep  5 23:31:58 2015
 52.68% done, estimate finish Sat Sep  5 23:31:57 2015
 57.96% done, estimate finish Sat Sep  5 23:31:57 2015
 63.22% done, estimate finish Sat Sep  5 23:31:57 2015
 68.49% done, estimate finish Sat Sep  5 23:31:57 2015
 73.75% done, estimate finish Sat Sep  5 23:31:57 2015
 79.01% done, estimate finish Sat Sep  5 23:31:57 2015
 84.28% done, estimate finish Sat Sep  5 23:31:57 2015
 89.55% done, estimate finish Sat Sep  5 23:31:57 2015
 94.82% done, estimate finish Sat Sep  5 23:31:57 2015
Total translation table size: 2048
Total rockridge attributes bytes: 25552
Total directory bytes: 72986
Path table size(bytes): 436
Max brk space used 5a000
94927 extents written (185 MB)
```
* You should have a ~200MB `linux.iso` file now [following is to verify your structure; from terminal in `<xboxhdm root dir>`]<br>
 ```
$ ls -l -h linux.iso 
... 186M Sep  5 23:31 linux.iso
```
* `configure` and `make` i386(!) QEMU [from terminal in `<xqemu root dir>`]<br>
 ```
$ ./configure --cc=clang --python=python2 --disable-kvm --disable-xen --disable-vnc --disable-user --target-list=i386-softmmu
Install prefix    /usr/local
BIOS directory    /usr/local/share/qemu
binary directory  /usr/local/bin
library directory /usr/local/lib
libexec directory /usr/local/libexec
include directory /usr/local/include
config directory  /usr/local/etc
local state directory   /usr/local/var
Manual directory  /usr/local/share/man
ELF interp prefix /usr/gnemul/qemu-%M
Source path       .
C compiler        clang
Host C compiler   cc
C++ compiler      c++
Objective-C compiler clang
ARFLAGS           rv
CFLAGS            -O2 -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2 -g 
QEMU_CFLAGS       -DHAS_LIBSSH2_SFTP_FSYNC -fPIE -DPIE -m64 -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64 -D_LARGEFILE_SOURCE -Wstrict-prototypes -Wredundant-decls -Wall -Wundef -Wwrite-strings -Wmissing-prototypes -fno-strict-aliasing  -Wno-string-plus-int -Wno-initializer-overrides -Wendif-labels -Wmissing-include-dirs -Wempty-body -Wnested-externs -Wformat-security -Wformat-y2k -Winit-self -Wignored-qualifiers -Wold-style-definition -Wtype-limits -fstack-protector-all   -I/usr/include/nss -I/usr/include/nspr  -pthread -I/usr/include/glib-2.0 -I/usr/lib/glib-2.0/include  -I/usr/include/libusb-1.0  -I/usr/include/pixman-1  
LDFLAGS           -Wl,--warn-common -Wl,-z,relro -Wl,-z,now -pie -m64 -g 
make              make
install           install
python            python2 -B
smbd              /usr/sbin/smbd
host CPU          x86_64
host big endian   no
target list       i386-softmmu
tcg debug enabled no
gprof enabled     no
...
libssh2 support   yes
TPM passthrough   no
QOM debugging     yes
vhdx              yes
```
  ```
$ make
  GEN   config-host.h
  GEN   trace/generated-tracers.h
  lt CC util/qemu-thread-posix.lo
  lt CC trace/default.lo
  lt CC trace/control.lo
  GEN   trace/generated-tracers.c
  ...
  CC    i386-softmmu/hw/block/dataplane/ioq.o
  CC    i386-softmmu/hw/block/dataplane/virtio-blk.o
  LINK  i386-softmmu/qemu-system-i386
```

* Create (compressed) base image for the 8GB Xbox HDD [from terminal in <xqemu root dir>]<br>
 ```
$ qemu-img create -f qcow2 xbox_harddisk.qcow2 8G 
Formatting 'xbox-5960.qcow2', fmt=qcow2 size=8589934592 encryption=off cluster_size=65536 lazy_refcounts=off 
```

* Boot a virtual machine with XboxHDM [from terminal in <xqemu root dir>]<br>
 ```
$ ./i386-softmmu/qemu-system-i386 -hda xbox-5960.qcow2 -cdrom ~/Data/Downloads/xboxhdm/xboxhdm/linux.iso 
```
  * XboxHDM will start up. Type `2` and hit enter<br>![2](http://i.imgur.com/1AxvadJl.png)
  * Now type `xboxhd` and hit enter<br>![xboxhd](http://i.imgur.com/5QS1pB3l.png)
  * Now type `yes` and hit enter<br>![yes](http://i.imgur.com/pBbGqwCl.png)
  * Now type `1` and hit enter<br>![1](http://i.imgur.com/I0XSbfQl.png)
  * Now type `yes` and hit enter<br>![yes](http://i.imgur.com/AF8M8cLl.png)
  * Now type `yes` and hit enter<br>![yes](http://i.imgur.com/Rm4e6jgl.png)
  * Now type `yes` and hit enter<br>![wait](http://i.imgur.com/uIdJuHRl.png)
  * This will take a while..<br>![wait](http://i.imgur.com/w3eGfupl.png)
  * Your HDD is ready now. You can close the window or use option `8` before to quit nicely (won't have any impact on your HDD image but it will say `Goodbye!` which is totally worth the effort).<br>![quit](http://i.imgur.com/I3eBitbl.png)


* Your image should be ~200MB now<br>
 ```
$ ls -l -h xbox-5960.qcow2 
... 176M Sep  6 00:13 xbox-5960.qcow2
```

* Now follow [Getting Started](https://github.com/espes/xqemu/wiki/Getting-Started) (You'd probably want to `configure ... && make` XQEMU next).