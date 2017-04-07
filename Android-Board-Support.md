# Eliminating delay when booting without ethernet cable attached

Break into the u-boot boot and change the default kernel boot arguments like so,

- power on
- press a key to break into u-boot. you'll get a '=>' prompt
- enter the following

`=> setenv bootargs 'console=ttymxc0,115200 init=/init video=mxcfb0:dev=lcd,SEIKO-WVGA,if=RGB666,bpp=24 video=mxcfb1:off video=mxcfb2:off video=mxcfb3:off vmalloc=256M androidboot.console=ttymxc0 consoleblank=0 androidboot.hardware=freescale cma=384M ip=none'`
`=> saveenv`
`=> reset`

This will add 'ip=none' to the kernel boot arguments which will prevent the kernel delaying whilst it waits for DHCP to obtain an IP address.

I've checked that (a) this eliminates the delay and (b) the IP address is subsequently picked up when I insert the cable.

# Prevent Android turning screen off

It is possible to turn the screen on when it goes off with 

`input keyevent 26`

To ensure display stays on go to Settings->Developer Settings and select Stay Awake
 
# Turn off Notification bar

TBD - This can be achieved by running an app full-screen but it would be useful to know how to disable this in the build

# Changing the Android boot animation

Use this walkthrough to prepare a bootanimation.zip file with the appropriate format

https://community.nxp.com/docs/DOC-330208

Connect to the device via USB and use `adb` to remount the file-system read/write
  
`adb shell mount -o rw,remount /system;`

Next copy the file across and flush the file-system
  
`adb push bootanimation.zip /system/media/bootanimation.zip;`

`adb shell sync;`

Reboot the board