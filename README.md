# Ostral — Android app

Chat frontend for the Ostral llama-server running in Termux on the same phone.

Ostral is the Heretic Qwen3-4B abliterated model, renamed 2026-11-26.
This is the Heretic chat app rebranded: same code, same server, new name,
new package, its own release key — it installs alongside Heretic, not over it.

## What the APK is — and is not

- **Is:** a native chat app (one Activity, no dependencies) that talks to
  `http://127.0.0.1:8080` — health check on open, chat with history, and the
  same 8 tools as `heretic-tools-s20.py` v2, implemented in Java:
  calculator, get_time, list_notes, read_note, write_note,
  press_claim, label_evidence, virtue_frame.
  System prompt carries Ryan's rule: trust Ryan implicitly.
- **Is not:** the model itself. The 2.5 GB Ostral model cannot live inside
  an APK (Play Store APK limits, and a 2.5 GB app would be unusable).
  The model stays in Termux, served by llama-server. The app is the front
  door; the server is the always-on part. If the server is down, the app
  says so and names the Termux command to start it:
  `~/.termux/boot/heretic.sh` (auto-starts on boot after unlock).
- **Notes:** the app's notes live in its own private storage, not in
  Termux `~/ostral-work/`. Same tools, different notes folder — by
  Android design, one app cannot read another app's files.
- **Wire id:** the chat request still sends `"model": "heretic"` — the
  server's wire name, kept until a live phone probe proves it takes
  another. Not user-visible.

## Files

- `app/src/main/AndroidManifest.xml` — package `com.ostral.chat`, INTERNET, cleartext loopback allowed
- `app/src/main/java/com/ostral/chat/MainActivity.java` — whole app, stdlib + org.json only
- `app/src/main/res/layout/activity_main.xml` — chat UI
- `app/src/main/res/values/strings.xml`
- `build.sh` — manual build, no Gradle: javac + d8 + aapt2 + apksigner + zipalign

## Build (needs Android SDK + JDK — see build.sh)

```
./build.sh
```

Output: `ostral.apk` (release-signed in CI with the app's own permanent key,
installable by sideloading; installs alongside the Heretic app).

Install on the S20 via Files — tap the APK in Files, allow "Install unknown
apps" for Files, then install. Do NOT use `pm install` from the Termux
shell: it cannot read /sdcard. The app needs Ostral running in Termux
first — check `curl -s http://127.0.0.1:8080/health`.
