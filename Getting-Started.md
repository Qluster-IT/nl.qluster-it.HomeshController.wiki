[Home](Home)

# Connect a Controller to a Satellite

**Contents:** [Before you start](#before-you-start) · [Prepare Satellite](#prepare-satellite) · [Pair the device](#pair-the-device) · [First successful event](#first-successful-event) · [Add a return direction](#add-a-return-direction)


## Before you start

1. Choose the sending Homey (**Controller**) and receiving Homey (**Satellite**).
2. Check [Compatibility](Compatibility) and your access to manage both systems. You use normal Homey accounts; there is no Homesh account or subscription setup.
3. Keep both on the same trusted LAN. Start with a named Flow, not audio, to avoid a hardware-dependent test.
4. Install [Homesh Controller](https://homey.app/a/nl.qluster-it.HomeshController/) on the sender and [Homesh Satellite](https://homey.app/a/nl.qluster-it.HomeshSatellite/) on the receiver.

## Prepare Satellite

On the **receiving Homey**, open Homesh Satellite's App Settings and read its four-digit PIN privately. Keep leading zeros.

[Satellite credential settings](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/App-Settings) explains the PIN and token. Do not generate a new token just to pair: installation already generates one.

## Pair the device

On Controller, open **Devices → add device → Homesh Controller → Homey (Satellite)**.

1. Choose the receiving Homey from the discovered list.
2. Enter that Homey's **Satellite PIN**.
3. Finish adding and give the device a clear name, for example `Office Homey`.

Pairing discovers Homey's mDNS announcements and checks the Satellite online endpoint, then trades the correct PIN for a token. It is not a Homey account sign-in.

[The device reference](Device-Satellite) covers its single Language setting, address changes and repair. There is no manual hostname, control-port, username or password field.

## First successful event

Create the receiving Flow **first**, with Satellite's 1/1/1 **This Flowcard started** and Triggername `WikiCheck`. Save it. Then use the corresponding Controller **Start Flowcard** action to send text `Hello office`, number `42`, and yes/no **Yes**.

Follow [the complete sending example](Examples-Send-Event) and [the receiving steps](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/Examples-Receive-Event). The expected result is a receiving Flow action showing the supplied text, not merely a green sending card.

If the name is missing, check [Trigger name missing](Troubleshooting#trigger-name-missing).

## Add a return direction

For a sensor on Satellite to start a Flow on the original Controller, install both apps on both Homeys and pair the reverse direction too. Use a different event name and avoid echo loops.

Next: [More examples](Examples), [all device actions](Device-Satellite-Flowcards-Actions), or [repair troubleshooting](Troubleshooting#pin-rejected-or-unauthorized).
