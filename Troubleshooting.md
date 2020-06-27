Before submitting an issue, please try these troubleshooting steps. If your issue is not resolved, feel free to submit an issue [here](https://github.com/Brandawg93/homebridge-nest-cam/issues/new?assignees=&labels=bug&template=bug_report.md&title=).

1. Check [Nest Status](https://status.nest.com/)
2. Check common [Error Codes Wiki](https://github.com/Brandawg93/homebridge-nest-cam/wiki/Error-Codes).
3. Ensure that your device only has 1 IP address (i.e. your Mac is not connected to WIFI and ethernet simultaneously).
3. Delete `persist` and `accessories` folders (Note: You may need to delete and re-add homebridge in the Home app)
4. Run `npm -g uninstall homebridge-nest-cam && npm -g --unsafe-perm i homebridge-nest-cam`