# Device compatibility
PAssist is only reliable when the device where it runs on it complies to the Android specifications for the two follwing features:
1. On an SMS_RECEIVED event, the received SMS must be broadcasted to all registered application independently of the current sleep state.
1. It must not suppress screen overlays in locked mode.
