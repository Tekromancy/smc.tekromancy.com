# Privacy Policy for Silent Mode Control & Silent Mode Control Pro

**Effective Date:** September 24, 2026  
**Last Updated:** September 24, 2026  
**Developer:** Tekromancy  
**Applications Covered:**
- **Silent Mode Control** (Package: `com.tekromancy.silentmodecontrol`)
- **Silent Mode Control Pro** (Package: `com.tekromancy.silentmodecontrolpro`)


---

## 1. Introduction & Core Philosophy
Tekromancy ("we", "us", or "our") develops **Silent Mode Control** and **Silent Mode Control Pro** with a fundamental **privacy-first, on-device architecture**.

We believe your phone calls, contact list, and personal schedules are strictly private. Both versions of Silent Mode Control are designed to function **without external web servers, without cloud databases, and without remote telemetry or tracking services**. All data processed by the application remains on your physical device.

---

## 2. Permissions & Data Access

Silent Mode Control requests and utilizes only the minimum system capabilities required to provide call scheduling and screening functionality:

| System Capability / Permission | Purpose | Where Data Is Handled |
| :--- | :--- | :--- |
| **Android Call Screening Role (`RoleManager.ROLE_CALL_SCREENING`)** | Enables the Android Telecom system to pass incoming calls to the app's `CallScreeningService` so the app can instruct the OS whether to silence, vibrate, allow, or block the call based on your active schedules. | Evaluated purely in memory in real time. Never shared. |
| **`android.permission.VIBRATE`** | Allows the app to trigger auxiliary vibration patterns for contacts configured with "Vibrate Only" or "Ring & Vibrate" modes. | Device hardware only. |
| **`android.permission.POST_NOTIFICATIONS`** *(Optional, Android 13+)* | Permits optional non-intrusive system notifications regarding screened calls or service status. | Device notification tray only. |
| **`android.permission.NFC`** *(Optional hardware capability)* | Enables writing and scanning user-initiated offline NFC tags to trigger focus profiles or bedtime snooze (`smc://...`). | Physical NFC tag only. No tag IDs or payloads are transmitted externally. |
| **`android.permission.READ_CALENDAR`** *(Optional)* | Queries local on-device calendar event availability (e.g. "Busy") to automatically silence calls during meetings without syncing event details. | Ephemeral check via Android ContentProvider. Event titles and participants are never stored or logged. |
| **`android.permission.BLUETOOTH_CONNECT`** *(Optional, Android 12+)* | Detects active connection to specific Bluetooth audio devices (e.g. Car Audio or Office Headset) for device-conditioned call screening rules. | Ephemeral device name matching only. No device identifiers are transmitted or stored remotely. |
| **Hardware Accelerometer / Gravity Sensor** | Powers the optional Flip-to-Shhh desk meeting mute feature. Z-axis gravity vectors are evaluated in memory to detect face-down placement on a flat surface. | Ephemeral in-memory evaluation only. Sensor data is never stored, logged, or recorded. |
| **Audio Accessory Detection & Synthesis (`AudioTrack`)** | Detects connected headphones or Bluetooth headsets to direct private chimes, DTMF telephone touch-tones, or ITU Morse tones for caller identification without audible loudspeaker disruption. | Generated locally in memory. Zero microphone or audio recording access. |
| **Ambient Light & Proximity Sensors (`SensorManager`)** | Powers optional Sensory Adaptation to scale chime volume and haptic intensity based on whether the device is in a dark pocket/bag or quiet room without requesting microphone permissions. | Ephemeral in-memory reading at call arrival. Sensor readings are never stored, logged, or recorded. |

> [!NOTE]
> **No Sensitive Call Log, Contacts, Location, or Network Permissions Requested:**  
> In strict accordance with Google Play's Permission Minimization and Sensitive Data Policies, Silent Mode Control **does NOT** declare `android.permission.INTERNET` and **does NOT** request broad `READ_CALL_LOG`, `READ_PHONE_STATE`, `READ_CONTACTS`, or location (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`) permissions.  
> - All call screening operates exclusively via modern Android Telecom `CallScreeningService`.  
> - Astronomical solar scheduling (dawn, sunrise, sunset, dusk) computes celestial positions using pure offline NOAA algorithms based on user-configured coarse coordinates without GPS access.  
> - Regional area code directories, spam storm flurry rate-limiting, and regex rule evaluations are 100% embedded and offline.

---

## 3. How Data Is Handled, Stored, and Shared

### A. Local Contact & Group Schedules
- When you define customized rules for phone numbers or groups (e.g., family, work, emergency), this information is stored locally in an encrypted Room SQLite database on your device's private application storage.
- You can optionally assign expiration timestamps (`expiresAt`) to temporary contact rules (such as delivery drivers or temporary contractors); once expired, the override is automatically bypassed on-device and falls back to standard group or global policies.
- Schedule setup codes (`SMC1:...`) are generated and decoded 100% client-side via standard offline Base64 URL serialization without any network requests.
- This data is never synchronized with any remote server or cloud account.

### B. Screened Call History & Local Performance Metrics
- When an incoming call is screened, the application records a timestamp, incoming phone number, resolution rule, on-device evaluation latency in milliseconds (`evaluationLatencyMs`), and the resulting action (e.g. Silenced, Vibrated, Allowed, Blocked) to your local on-device audit history.
- This audit log is stored locally only to provide you with visibility into call screening decisions and verify real-time performance.
- You can export your audit logs directly to a local CSV file of your choice via the Android Storage Access Framework (SAF) system picker without granting the app any storage permissions.

### C. Zero Third-Party Sharing & Zero Cloud Telemetry
- **No Remote Servers:** We do not operate remote servers that collect, store, or process user data.
- **No Analytics SDKs:** Neither version includes Google Firebase, Crashlytics, Mixpanel, AppsFlyer, or any external analytics tracking tools.
- **No Third-Party Ad Networks:** Neither version contains third-party advertising SDKs (e.g., Google AdMob, Unity, AppLovin). The Free edition features only an internal, static in-house promotion to upgrade to the Pro edition. No Advertising IDs (AAID) are collected or accessed.
- **No Data Selling:** We do not sell, rent, license, or disclose user data to data brokers, advertisers, or third parties under any circumstances.

### D. Offline Encrypted Backups & Automated Log Hygiene
- **Storage Access Framework (SAF) Backups:** When you export or restore backups, the file is transferred directly to your local file location of choice using Android's system document picker without requiring broad storage permissions.
- **Client-Side Encryption:** Backups may be optionally encrypted with a user-defined passphrase using PBKDF2 key derivation and AES-256-GCM. Encryption and decryption occur 100% on your device; keys are never transmitted or stored remotely.
- **Automated Log Hygiene:** Call screening audit logs can be configured to automatically prune entries older than 14, 30, or 90 days.

---

## 4. User Control & Data Deletion (Google Play Compliance)

You have full, permanent control over all data stored within the app:

1. **In-App History Erasure:**  
   You can delete all call screening history logs at any time by navigating to:  
   **Dashboard > Info Icon (About & Privacy) > Clear Screened Call History**, or via the History screen.
2. **Deleting Rules & Numbers:**  
   Individual phone numbers, groups, and schedules can be modified or permanently removed at any time from the Contacts or Groups screens.
3. **Complete Device Deletion:**  
   Because all application data is stored in the local Android app sandbox:
   - Go to Android **Settings > Apps > Silent Mode Control > Storage & Cache > Clear Data / Storage**.
   - Or simply uninstall the application. All local databases, preferences, and cached files are immediately and permanently erased by the operating system.

---

## 5. Children's Privacy
Silent Mode Control is intended for general audiences (aged 18 and older). We do not knowingly collect, process, or solicit personal data from children under the age of 13 (or under 16 in certain jurisdictions), in full compliance with the Children’s Online Privacy Protection Act (COPPA) and Google Play Families Policy.

---

## 6. Security
We protect your data by keeping it local to your device. The application relies on the security sandbox enforced by the Android Operating System, preventing other non-privileged applications from accessing Silent Mode Control's internal SQLite database or settings.

---

## 7. Policy Changes
We may update our Privacy Policy periodically to reflect changes in legal requirements or platform updates. Any updates will be accompanied by an updated "Effective Date" at the top of this document and will be reflected within the in-app Privacy Policy dialog.

---

## 8. Contact Us
If you have any questions, feedback, or concerns regarding this Privacy Policy or our on-device data practices, please contact us:

- **Developer:** Tekromancy
- **Email:** support@tekromancy.com
- **Website:** https://tekromancy.com
