# Homesh Satellite integration

[Home](Home) · [Getting started](Getting-Started)

Homesh Satellite is required on the receiving Homey for a working Controller
connection. The Controller provides the sending device and actions; the
Satellite receives messages and exposes its trigger tokens.

## Set up and test

1. Install [Homesh Satellite on the receiving Homey](https://github.com/Qluster-IT/nl.qluster-it.HomeshSatellite/wiki/Getting-Started).
2. Follow [the Controller connection setup](Getting-Started), including the
   Satellite's network and authentication settings.
3. Follow [Send your first event](Examples-Send-Event).
4. Match the event name and connect the receiving tokens to a harmless
   notification. Check the expected test value.

Use the [compatibility guide](Compatibility) to choose the roles and platforms.
Both apps need the correct local connection; installing a device does not
automatically choose what receiving Flows should do.
Keep shared connection credentials private and use the
[troubleshooting steps](Troubleshooting) if the test does not arrive.
