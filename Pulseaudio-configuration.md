AndroidAuto's audio packets are delivered in very small chunks. Due this configuration adjustment of PulseAudio might be needed to avoid audio glitches.

Add/override below lines in **/etc/pulse/daemon.conf**

> default-fragments = 5

> default-fragment-size-msec = 2

In **/etc/pulse/default.pa** add **tsched=0** on the line of 'load-module module-udev-detect'

> load-module module-udev-detect tsched=0

After config changes you must restart your pulseaudio instance. You can do it using **pulseaudio -k** command on by restarting your device.