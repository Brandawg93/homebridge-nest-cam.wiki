### 5XX
  * These errors are typically Nest server related issues and will usually go away on their own.
  * Check the [Nest Status Page](https://status.nest.com/) to see if these errors are related to the Nest service being down.

### 403
  * These errors occur when your `"googleAuth"` object in your `config.json` is no longer valid.
  * Reauthenticate by logging in again and setting up your `"googleAuth"` object.

### 404
  * These errors occur when your cameras are either offline or turned off.
  * Check your router to ensure that your cameras have internet connection and ensure that they are tuned on in the Nest app.

### 429
  * These errors occur when you have several cameras and homebridge is contacting Nest too quickly.
  * Lower your `alertCheckRate` to contact Nest less often.

### EAI_AGAIN
  * These errors occur when your DNS provider is unable to translate nest.com to an associated IP address.
  * Check your firewall and antivirus settings.
  * Related issue: [112](https://github.com/Brandawg93/homebridge-nest-cam/issues/112)

### ENETUNREACH
  * These errors occur when homebridge cannot reach out to the internet.
  * Check your network connection.
  * Related issue: [105](https://github.com/Brandawg93/homebridge-nest-cam/issues/105)

### ENOTFOUND
  * These errors occur when homebridge cannot connect to the specified web address.
  * Make sure you can ping the web address in terminal on the device running homebridge.
  * Check your firewall and antivirus settings.

### ETIMEOUT
  * These errors occur when it takes homebridge too long to connect to the specified web address.
  * Make sure you can ping the web address in terminal on the device running homebridge.
  * Check your firewall and antivirus settings.
