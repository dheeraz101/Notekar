# Privacy Policy: NoteKar

NoteKar operates on an **offline-first and privacy-focused architecture**.

- 🛡️ **No Tracking & Analytics SDKs:** No third-party ad networks, telemetry trackers, or profiling SDKs are embedded in the app or website.
- 💾 **Local Data Storage:** All user moments, notes, tags, and settings are stored locally on your device (using Isar and `SharedPreferences` in the Android app, and IndexedDB and `localStorage` in the Web PWA).
- 🔒 **No Account or Cloud Log Sync:** Core time logging and journal entries remain strictly on your device. We do not operate remote databases storing your entries.
- 📡 **Transparent Network Access:**
  - The Android app and Web PWA contact public GitHub endpoints strictly for software update checks, release notes, and bulletin feeds.
  - No user-authored notes, timestamps, tags, or personal profiles are ever transmitted in these requests.
  - The public website and web app are hosted via Vercel.
- 📲 **System Backups:** Optional Android OS system backup (e.g., Google Drive) is managed directly by the Android operating system if enabled by the user.

👉 **View full detailed document:** **[privacy.html](privacy.html)** or online at **[https://notekarapp.vercel.app/privacy.html](https://notekarapp.vercel.app/privacy.html)**

---

*Contact: yabp.support@gmail.com | Maintained by @dheeraz101*

## Opt-In NetworkGate, Vault Encryption & Third-Party Credits
- **NetworkGate (Opt-In Only):** NoteKar Android operates 100% offline by default. Network requests are strictly gated behind user opt-in (`NetworkGate`) and limited to GitHub release checks (`github.com`, `api.github.com`) and allowlisted GitHub cover image hosts (`raw.githubusercontent.com`, `*.githubusercontent.com`). Zero telemetry or analytics are ever transmitted.
- **Encrypted `.notekar-vault` Exports:** Vault backups use PBKDF2-SHA256 (>= 100,000 iterations) key derivation and AES-256-GCM authenticated encryption locally on your device.
- **3D & Asset Credits:** Powered by Google Filament 3D rendering and CC-BY-4.0 licensed assets where applicable.
