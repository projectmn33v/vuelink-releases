# Privacy Policy for VueLink

**Applies to:** VueLink (`com.mnbbvlabs.vuelink.remote`) and optional companion **VueLink TV Helper** (`com.mnbbvlabs.vuelink.helper`)  
**Effective Date:** December 31, 2026  
**Last Updated:** December 31, 2026  
**Contact:** projectmn33v@gmail.com

VueLink is a local-network, Bluetooth, and infrared universal remote control app for Android TV. **We do not operate cloud servers, do not require accounts, do not display ads, and do not sell or share personal information with third parties.**

## 1. Data We Process (On-Device / Local Network Only)

- **Local Network Discovery & Pairing:** mDNS/LAN IP addresses, TV names, TLS pairing certificates, and optional 4-digit TV Helper PIN used strictly to communicate directly with your TV on your home Wi-Fi.
- **Audio / Voice (Optional):** Only while you actively press the Mic button, audio is streamed directly to your paired TV over local Wi-Fi (Android TV Remote v2) or handed to Android's native `SpeechRecognizer` for dictation. Audio is never saved to storage or sent to the developer.
- **Local App Preferences:** Layout choices, IR profiles, custom key maps, last paired TV name/IP, and volume estimate stored strictly on-device in Android DataStore.
- **Diagnostics Log (User-Initiated Only):** An in-memory ring buffer keeps recent redacted connection events and is never sent automatically. It is shared only if you explicitly choose Copy, Share, or Email Feedback.
- **Optional Support / Tips (UPI):** Choosing "Buy me a Toffee" opens your installed UPI app via standard Android Intent. VueLink never processes or stores financial credentials.

## 2. Permissions

- **Internet / Wi-Fi / Multicast:** Direct local-network control of your Smart TV (ports `6466`/`6467` for Android TV Remote v2; port `8765` for optional TV Helper).
- **Bluetooth (`neverForLocation`):** Bluetooth HID pointer/keyboard connection to your TV without deriving location.
- **Transmit IR:** Infrared blasting on phones with IR hardware (optional).
- **Record Audio (Optional, Runtime):** Voice search / dictation only when you tap the Mic button.
- **Vibrate, Foreground Service & Post Notifications:** Haptics and active session notification.

## 3. Optional Companion: VueLink TV Helper

`com.mnbbvlabs.vuelink.helper` runs strictly on your home LAN (port `8765`, protected by a 4-digit PIN). Optional permissions (`SYSTEM_ALERT_WINDOW`, `WRITE_SETTINGS`, `BIND_ACCESSIBILITY_SERVICE`, `BIND_NOTIFICATION_LISTENER_SERVICE`, `MEDIA_PROJECTION`) operate solely for local TV control requested by the user and send no data to external servers.

## 4. Third-Party SDKs & Deletion

VueLink includes **no ads**, **no analytics**, and **no third-party crash reporting SDKs**. Delete all local data anytime via **Android Settings → Apps → VueLink → Storage → Clear data**, or by uninstalling. For deletion of any feedback email you sent, contact **projectmn33v@gmail.com**.

## 5. Children's Privacy

VueLink is intended for general adult household use (18+) and does not knowingly collect personal information from children under 13.
