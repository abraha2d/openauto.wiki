### Hands-free profile setup
[Here](https://scribles.net/enabling-hands-free-profile-on-raspberry-pi-raspbian-stretch-by-using-pulseaudio/) is great tutorial how to setup OFono on the Raspberry PI 3.

### Enable webrtc echo cancellation
1. Edit /etc/pulse/default.pa

> $ sudo nano /etc/pulse/default.pa

2. At the end of file paste below code

`### Echo cancel and noise reduction`

`.ifexists module-echo-cancel.so`

`load-module module-echo-cancel aec_method=webrtc aec_args="mobile=1 digital_gain_control=1 analog_gain_control=0 comfort_noise=0 no$`

`set-default-source ec_out`

`set-default-sink ec_ref`

`.endif`


