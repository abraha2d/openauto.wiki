AndroidAuto's audio packets are delivered in very small chunks. Due this configuration adjustment of PulseAudio might be needed to avoid audio stuttering.

Add/override below lines in **/etc/pulse/daemon.conf**

> default-fragments = 2

> default-fragment-size-msec = 5

> deferred-volume-safety-margin-usec = 1

> flat-volumes = no

> realtime-scheduling = no

After config changes you must restart your pulseaudio instance. You can do it using **pulseaudio -k** command on by restarting your device.