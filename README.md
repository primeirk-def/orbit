# Orbit

**Private, offline-first personal organizer for everyone.**

All notes, tasks, calendar, reminders, voice notes, finances, loyalty cards and
habits are stored locally on your phone. There is no account, no cloud sync and
no analytics — your data never leaves the device.

The only optional network features are the weather forecast and the update check
(GitHub Releases, no personal data sent).

## Which build do I need?

| | **Orbit** (free) | **Orbit Plus** |
|---|---|---|
| Notes, tasks, calendar, reminders | ✅ | ✅ |
| Voice notes (recording & playback) | ✅ | ✅ |
| **Offline speech-to-text for voice notes** | — | ✅ (Russian model) |
| Finances, loyalty cards, habits | ✅ | ✅ |
| Board clips & attachments | ✅ | ✅ |
| Business card, search, backup, themes | ✅ | ✅ |
| Diagnostics & local logs | ✅ | ✅ |
| Works without Google services | ✅ | ✅ |
| App size | ~6 MB | ~90 MB |

**Orbit Plus** adds offline speech recognition (Vosk). Currently the bundled model
is **Russian** — voice notes in Russian are transcribed on the device, without
internet and without Google services. English recognition requires the English
Vosk model (not bundled yet). Everything else is the same as the free build; the
extra size comes from the speech model.

**Test builds** (`Orbit test`, `Orbit Plus test`) are beta-channel builds with the
same features. Use them only if asked to test.

## Languages

Russian and English. The app follows the system language by default; you can switch
in **Me → Settings → Language** (System / Russian / English).

## Install and update

1. Open [Releases](../../releases) and download the latest `Orbit-Plus-*.apk`
   (or `Orbit-*.apk` for the free build).
2. Allow install from this source when Android asks.
3. Updates: **Me → Diagnostics → Updates → Check for updates**. The app compares
   its version with the latest GitHub release and offers to download the new APK.

## Privacy

- No account, no cloud, no tracking, no ads.
- Data is stored in the app's private storage on the device.
- Backup is created locally (ZIP with JSON + media) and shared only when you choose.
- Crash reports and logs stay on the phone until you press “Share log”.
- Android permissions are used only for the features you enable (reminders,
  notifications, camera, microphone).

## Requirements

- Android 10+ (API 29)
- Works on Android 16 and OEM shells (ColorOS, HyperOS/MIUI, EMUI, Vivo)
- Notifications and exact alarms permissions are needed for reliable reminders

## Diagnostics

If something goes wrong: **Me → Diagnostics → Event log → Share log** and send the
file to the developer. The log contains only technical data (version, device model,
events), never your notes or personal content.
