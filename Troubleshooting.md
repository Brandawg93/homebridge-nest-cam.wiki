Before submitting an issue, please try these troubleshooting steps. If your issue is not resolved, feel free to submit an issue [here](https://github.com/Brandawg93/homebridge-nest-cam2/issues/new?assignees=&labels=bug&template=bug_report.md&title=).

1. Check [Nest Status](https://status.nest.com/)
2. Delete `persist` and `accessories` folders (Note: You may need to delete and re-add homebridge in the Home app)
3. Run `npm -g uninstall homebridge-nest-cam2 && npm -g i homebridge-nest-cam2`
4. Add `"disableAudio": true` to the config options