# Device compatibility
PAssist is only reliable when the device, where it runs on it, complies to the Android specifications for the two following features:
1. On an SMS_RECEIVED event, the received SMS must be notified to all registered broadcast receivers, independently of the current sleep state.
1. It must not suppress screen overlays even when the screen is locked.

The following matrix shows whether PAssist runs smoothly or not on the folowing devices.
If you have feedback about your own device, not listed here, please  let me know ([frimtec@gmx.ch](mailto:frimtec@gmx.ch)).

| Device        | Android Version | Feature 1 | Feature 2 |
| ------------- |:---------------:|:---------:|:---------:|
