Q: Why are there two sets of cameras?

A: When updating from 1.x to 2.x, you will see two sets of your cameras. Just delete the ones that are not working and set up your automations with the new cameras.

Q: How do I enable motion detection alerts?

A: Open the camera feed and press the settings gear in the top left. Select notifications and enable "Notifications on this device".

Q: Why is the stream slow/lagging/skipping?

A: Your device running Homebridge must encode the stream into a format that iOS can recognize. This requires significant processing power for devices such as a Raspberry Pi. For more info, please read this issue.

Q: I'm getting a 4XX/5XX error code. What should I do?

A: Check the [Error Codes page](https://github.com/Brandawg93/homebridge-nest-cam/wiki/Error-Codes) to see how to resolve various error codes.

Q: Does this plugin work on HOOBS?

A: This plugin was developed with [Homebridge](https://github.com/nfarina/homebridge). It may work on HOOBS but has not been tested. If you use HOOBS, use this plugin at your own risk, or [migrate to homebridge](https://github.com/homebridge/homebridge-raspbian-image/wiki/How-to-migrate-from-HOOBS-to-Homebridge).
