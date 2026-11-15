[Home](Home)

# App Settings

**Contents:** [Open settings](#open-settings) · [Micro Web Server](#micro-web-server) · [Apply changes](#apply-changes) · [Not connection settings](#not-connection-settings)


## Open settings

On the **Controller Homey**, open Homey's app management, select **Homesh Controller**, and open its settings. The exact menu placement varies with the Homey client; these are app settings, not the Homey (Satellite) device's settings.

## Micro Web Server

| Control | Purpose and default |
| --- | --- |
| **Ftp Port** (`microWebServerFtpPort`) | **5081** is set at app startup when no truthy value is stored. It selects the FTP browsing port for Micro Web Server on the Controller Homey. It does not choose the Satellite connection port. |


FTP means File Transfer Protocol. Here it is used to browse files for **Play Controller's Micro Web Server sound**. The client connects to Controller's own local address. The UI accepts a nonempty 1–5-digit value; use the actual valid port configured in your Micro Web Server setup, normally 5081.

There are no FTP username, password, TLS or host controls here. The client supplies only host/port and uses its library defaults. A password-protected server may not work with this browser.

## Apply changes

Enter the FTP port and click **Update Settings**. The app stores it through Homey's settings and immediately reinitialises the browsing client when the setting changes. A Homey restart is not part of this setting's intended apply sequence.

For normal named-event use, leave it unchanged. For file playback, ensure Micro Web Server actually runs on Controller and holds a short audio file. File delivery is built as `http://CONTROLLER_ADDRESS:5080/file-path`: **HTTP port 5080 is fixed in the listener**, even if you change FTP browsing.

## Not connection settings

This page has only that one app setting. Google speech **Language** is under [device settings](Device-Satellite#device-settings). Receiving PIN/token are under [Satellite App Settings](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/App-Settings). Homesh has no manual Satellite HTTP-port setting.

Next: [Micro Web Server example](Examples#local-file-playback) or [all actions](Device-Satellite-Flowcards-Actions).
