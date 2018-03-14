1. Open **openauto.rules** file
> $ sudo nano /etc/udev/rules.d/openauto.rules

2. Add below lines at the end of the **openauto.rules** file

> SUBSYSTEM=="usb", ACTION=="remove", ENV{ID_VENDOR_ID}=="18d1", ENV{ID_MODEL_ID}=="2d00", RUN+="/sbin/halt -p"

> SUBSYSTEM=="usb", ACTION=="remove", ENV{ID_VENDOR_ID}=="18d1", ENV{ID_MODEL_ID}=="2d01", RUN+="/sbin/halt -p"


