PAssist is only reliable when the device is complient to the original Android specification. 

***

## Potential issues
Especially the two following features are critical for a reliable use of PAssist:
* F1) On an SMS_RECEIVED event, the received SMS must be notified to all registered broadcast receivers, independently of the current sleep state (e.g. Huawei devices have a very aggressive battery optimization mode, which can hinder the proper delivery of SMS to registered apps during deep-sleep mode).
* F2) It must not suppress screen overlays when the screen is locked (e.g. some Samsung devices suppress apps in the lock mode after some delay).

The following table shows whether PAssist runs smoothly or not on the listed devices.
If you have feedback about your own device not listed here or if you know of a workaround for a listed issue, please let me know [frimtec@gmx.ch](mailto:frimtec@gmx.ch).

***

## Device/Compatibility table
| Device | Android Version | Compatibility | Known issues | Workaround |
| :--- |:----:|:----:|:--- |:--- |
| Google Pixel 4 | 10 | :sunny: | | |
| Google Pixel 2 | 9/10 | :sunny: | | |
| Nokia 6.1      | 9  | :sunny: | | |
| Nokia 2      | 7.1  | :sunny: | | |
| Samsung Galaxy S8 | 9  | :sunny: | | |
| Sony Xperia XZ2 | 9  | :sunny: | | |
| Huawei P20 Pro | 9  | :sunny: | F1) SMS are not delivered reliable during deep sleep mode.| Use PAssist Version >= 1.2.3. |
| Huawei P9 | 7  | :sunny: | F1) SMS are not delivered reliable during deep sleep mode.| Use PAssist Version >= 1.2.3. |
| Samsung Galaxy Note 10 | 9 | :cloud: | F2) When screen is locked, alarm overlays are suppressed after 10 seconds.| |

***

## How to test
1. Configure PAssist:
   * Set an operations center contact with a phone number that you can control - where you can send SMS from.
   * Set the on-call state to "manually on" via the context menu. 
     
     ![Enable "Manually on"](https://github.com/frimtec/pikett-assist/blob/master/images/PAssist_21.png) ![Configured for testing](https://github.com/frimtec/pikett-assist/blob/master/images/PAssist_22.png)
1. Lock the phone and let it untouched for about an hour - to ensure the device is in deep sleep mode.
1. Send an SMS from the operations center phone number to your phone under test.
1. Test for the critical features:
   * F1: Within a few seconds, PAssist must start the on-call alarm.   
   * F2: The on-call alarm should stay visible on the screen and the ringtone should keep on playing as long as you don't confirm the alarm with the swipe button. 
     
        ![On-call alert view](https://github.com/frimtec/pikett-assist/blob/master/images/PAssist_02.png)