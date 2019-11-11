PAssist is only reliable when the device is compliment to the original Android specification. 

## Potential issues
Especially the two following features are critical for a reliable use of PAssist:
1. On an SMS_RECEIVED event, the received SMS must be notified to all registered broadcast receivers, independently of the current sleep state (e.g. Huawaei devices have a very aggressive battery optimization mode, which can hinder the proper delivery of SMS to registered apps during deep-sleep mode).
1. It must not suppress screen overlays when the screen is locked (e.g. some Samsung devices suppress apps in the lock mode after some delay).

The following matrix shows whether PAssist runs smoothly or not on the following devices.
If you have feedback about your own device not listed here or if you know of a workaround for a listed issue, please let me know ([frimtec@gmx.ch](mailto:frimtec@gmx.ch)).

## Device/Compatibility table
| Device | Android Version | Compatibility | Known issues |
| :--- |:----:|:----:|:--- |
| Google Pixel 2 | 9/10 | :sunny: | |
| Nokia 6.1      | 9  | :sunny: | |
| Samsung Galaxy Note 10 | 9 | :cloud: | 2) When screen is locked, alarm overlays are suppressed after 10 seconds.| 
| Huawei P20 Pro | 9  | :zap: | 1) SMS are not delivered reliable during deep sleep mode.|

## How to test