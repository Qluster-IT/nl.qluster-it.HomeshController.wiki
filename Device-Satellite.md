[Home](Home) → [Devices](Devices)

# Homey (Satellite)

**Contents:** [What this device represents](#what-this-device-represents) · [Pairing](#pairing) · [Device settings](#device-settings) · [Repair and address changes](#repair-and-address-changes) · [Flowcards](#flowcards) · [Example](#example)


## What this device represents

This is Controller's only active device type (`satellite`). It represents another Homey running Homesh Satellite. Connectivity is LAN, device class is **other**, and its capability list is empty. There is no direct switch, volume, LED colour picker or sensor reading on this tile.

## Pairing

Install Satellite on the receiving Homey first. Add **Homey (Satellite)** on Controller, choose the discovered Homey, enter its four-digit Satellite PIN, and finish adding it.

The PIN hands Controller the receiving app's token. The selected discovery ID identifies the device; the address and token are stored with the device. No manual address or port field is supplied.

See [Controller setup](Getting-Started) and [Satellite PIN settings](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/App-Settings).

## Device settings

Open this device's settings in Homey, then its advanced settings if your client presents that section.

| Setting | Purpose and default |
| --- | --- |
| **Language** (`languagecode`) | **en-GB** by default. Used only by **Start TTS (Google)**. It does not change Athom speech, event names or app language. Select a supported value and save the device settings. |


Available values are exactly:

| Code | Label |
| --- | --- |
| `en-GB` | English (GB) |
| `en-US` | English (US) |
| `nl-NL` | Dutch (NL) |
| `nl-BE` | Dutch (BE) |
| `de-DE` | German (DE) |
| `de-LU` | German (LU) |
| `fr-FR` | French (FR) |
| `fr-BE` | French (BE) |
| `es-ES` | Spanish (ES) |
| `it-IT` | Italian (IT) |
| `sv-SV` | Swedish (SV) |
| `no-NO` | Norwegian (NO) |


The dropdown's published label/code is documented as-is; it is not a guarantee of voice availability from the external Google service.

Controller's **Ftp Port** is separate under [App Settings](App-Settings), and Satellite's PIN/token live in the other app's settings.

## Repair and address changes

Use the existing device's **Repair** operation to enter the current Satellite PIN and obtain its current token. This preserves references to the device in Flows. After a token rotation, repair all Controller devices that target that Satellite.

Homey discovery callbacks update the stored address when the matching discovery result changes. They do not perform a live availability test. If a router or server restart leaves **No Response**, follow [restart troubleshooting](Troubleshooting#no-response-after-a-restart).

Deleting this device removes the Controller target; it does not uninstall Satellite or delete receiving Flows. Avoid deletion as the first repair step.

## Flowcards

[Flowcards overview](Device-Satellite-Flowcards) → [Actions](Device-Satellite-Flowcards-Actions). All nine Controller cards are scoped to this device type.

## Example

Name the device `Office Homey`, save a Satellite receiving event `WikiCheck`, then use its 1/1/1 **Start Flowcard** action. Send text, number and yes/no values to a saved receiving Flow.

Next: [Send your first event](Examples-Send-Event).
