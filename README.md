# Orbit

**Private, offline-first personal organizer for everyone.**

All notes, tasks, calendar, reminders, voice notes, finances, loyalty cards and
habits are stored locally on your phone. There is no account, no cloud sync and
no analytics — your data never leaves the device.

The only optional network features today are the weather forecast and the update
check (GitHub Releases, no personal data sent). If ads are added to the free build
later, the Privacy section will say so before release.

## Which build do I need?

| | **Orbit** (free) | **Orbit Plus** (RU) | **Orbit Plus EN** (test) |
|---|---|---|---|
| Notes, tasks, calendar, reminders | ✅ | ✅ | ✅ |
| Voice notes (recording & playback) | ✅ | ✅ | ✅ |
| **Offline speech-to-text** | — | ✅ Russian | ✅ English |
| Finances, loyalty cards, habits | ✅ | ✅ | ✅ |
| Board clips & attachments | ✅ | ✅ | ✅ |
| Business card, search, backup, themes | ✅ | ✅ | ✅ |
| Diagnostics & local logs | ✅ | ✅ | ✅ |
| Works without Google services | ✅ | ✅ | ✅ |
| App size | ~6 MB | ~90 MB | ~85 MB |

**Orbit Plus** adds offline speech recognition (Vosk). The main Plus build includes
the **Russian** model: voice notes in Russian are transcribed on the device, without
internet and without Google services. Everything else is the same as the free build;
the extra size comes from the speech model.

**Orbit Plus EN** is a test build with the **English** model (en-US) instead of
Russian — same features, used to validate English recognition. If you need both
languages, tell us: a combined build is planned.

> **During the test period both builds are free and contain no ads.**

### Do I need Plus?

**No, if you type your notes.** The free build does everything except voice
transcription. Plus is only worth it if you dictate voice notes and want them
transcribed **on the device** (no Google, no internet).

> Free = everything for daily planning. Plus = the same + offline speech-to-text.

**Test builds** (`Orbit test`, `Orbit Plus test`) are beta-channel builds with the
same features. Use them only if asked to test.

## Languages

Russian and English. The app follows the system language by default; you can switch
in **Me → Settings → Language** (System / Russian / English).

## Install and update

1. Open [Releases](../../releases) and download the build you need:
   - `Orbit-*.apk` — free build;
   - `Orbit-Plus-*.apk` — Plus with Russian speech model;
   - `Orbit-Plus-EN-*.apk` — test build with English speech model.
2. Allow install from this source when Android asks.
3. Updates: **Me → Diagnostics → Updates → Check for updates**. The app compares
   its version with the latest GitHub release and offers to download the new APK.

## Privacy

- **No account and no cloud sync** — your records stay on the phone.
- **No third-party analytics** and no selling of your data.
- Test builds contain **no ads**. Ads may appear in the free build in the future
  to keep the project running; **Orbit Plus will stay ad-free**.
- Data is stored in the app's private storage on the device.
- Backup is created locally (ZIP with JSON + media) and shared only when you choose.
- Crash reports and logs stay on the phone until you press “Share log”.
- Android permissions are used only for the features you enable (reminders,
  notifications, camera, microphone).
- **Voice notes never leave the device.** Recording is local; in Orbit Plus the
  transcription runs on the phone (Vosk). Nothing is sent to Google or to us.

## Contact

Feedback, bug reports and ideas: **prime.irk@gmail.com**

If the app crashes, please attach a log: **Me → Diagnostics → Event log → Share log**.

## Requirements

- Android 10+ (API 29)
- Works on Android 16 and OEM shells (ColorOS, HyperOS/MIUI, EMUI, Vivo)
- Notifications and exact alarms permissions are needed for reliable reminders

## Diagnostics

If something goes wrong: **Me → Diagnostics → Event log → Share log** and send the
file to the developer. The log contains only technical data (version, device model,
events), never your notes or personal content.
