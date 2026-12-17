# Privacy Policy for EyeCare Pro

**Last Updated:** December 17, 2026

Your privacy is our highest priority. **EyeCare Pro** is designed to function completely locally and offline with zero analytics, tracking, or personal data collection. This policy explains how we handle settings data and browser permissions.

## 1. Local-First Data Storage
All primary settings, preferences (such as your reminder intervals, sound profiles, and smart pausing blacklists), and your daily break counts are stored exclusively on your device. We use the standard `chrome.storage` API:
* **`chrome.storage.sync`**: Used to save settings. If you are signed into Chrome with sync enabled, these settings sync across your own devices via Google's secure sync service.
* **`chrome.storage.local`**: Used for caching and local-only configuration parameters.
* **`chrome.storage.session`**: Used for temporary session state (such as detecting fresh browser startups) and automatically cleared when Chrome closes.

We have no access to your settings, blacklists, or local data streams.

## 2. Permissions & Data Usage
EyeCare Pro requires specific browser permissions to provide its vision-health features. We follow the principle of **Least Privilege**:

- **Alarms (`alarms`)**: Used to schedule break intervals. Timing data is processed locally to trigger reminders.
- **Storage (`storage`)**: Used to save your customized preferences locally.
- **Tabs (`tabs`)**: Used exclusively for the **"Smart Pausing"** feature. The extension checks the hostname of the currently active tab against your local blacklist (e.g., streaming or meeting sites) to intelligently delay reminders. **We do not monitor, log, or transmit your browsing history.** The check happens entirely on your device in real-time, and no record of the sites you visit is kept.
- **Notifications (`notifications`)**: Used to send system-level alerts when a break is due.
- **System Display (`system.display`)**: Used to center the break popup on your active monitor.
- **Windows (`windows`)**: Used to create, display, and manage the focus of the break reminder popup window.

## 3. No Telemetry & External Requests
EyeCare Pro does **not** include analytics, tracking scripts, or telemetry:

- **Zero Data Collection**: No personal data, usage events, web page URLs, or search queries are ever collected, logged, or transmitted.
- **100% Offline Operation**: During normal use, EyeCare Pro makes no external network requests (no remote scripts, fonts, or API calls).
- **Uninstall Callback**: If you uninstall the extension, Chrome opens an optional feedback page hosted on our website (`https://upg-home.com/extensions/uninstall_eye_care_pro.html`) where you may optionally share why you uninstalled. No extension data is passed to this page.

## 4. No Advertising & Selling of Data
We do not serve advertisements, use tracking pixels, or sell any user data to third parties. The extension is fully free with all features unlocked.

## 5. Compliance
EyeCare Pro is fully compliant with the **Chrome Web Store User Data Policy**, including the "Limited Use" requirements. We ensure that data access is limited to what is necessary to provide and improve the user-facing features of the extension.

## 6. Contact
If you have questions about this policy or our privacy practices, please contact us at **ronen.developer.2@gmail.com** or through the developer support link on the Chrome Web Store.
