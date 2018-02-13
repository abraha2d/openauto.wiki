By default, visibility of mouse cursor on Raspberry PI 3 is disabled. There is no configuration yet to enable or disable cursor visibility.

In order to make cursor visible you must edit the code:

1. Open autoapp/USB/USBMain.cpp and find below line:

> qApplication.setOverrideCursor(Qt::BlankCursor);

2. Change the line to:
> //qApplication.setOverrideCursor(Qt::BlankCursor);

3. Trigger openauto build