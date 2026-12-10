# Padel Pulse Beta

Padel match scoring for Android phones, with an optional Wear OS companion so you
can score from your wrist.

This repository holds install files only (signed APKs and the F-Droid feed), not
source code. Install page: <https://sivivatu.github.io/padel-pulse-beta/>

- [1. Install the phone app (F-Droid)](#1-install-the-phone-app-f-droid)
- [2. Install the watch app (from your phone)](#2-install-the-watch-app-from-your-phone)
- [Troubleshooting](#troubleshooting)
- [Alternative: install the watch app from a computer](#alternative-install-the-watch-app-from-a-computer)
- [Verify the downloads](#verify-the-downloads)

## 1. Install the phone app (F-Droid)

1. Add the shared **Sivivatu Apps** repository: open <https://sivivatu.github.io/fdroid/>
   on your phone and tap the add link, or in F-Droid go to **Settings → Repositories → +**
   and paste:

   ```text
   https://sivivatu.github.io/fdroid/repo?fingerprint=133465E78E767C9691C06786F8C286144EF43CBF5A2565D0285AB4CBFB072A1B
   ```

2. Refresh F-Droid, search for **Padel Pulse Beta** and tap **Install**.

Updates to the phone app then arrive through F-Droid as normal.

## 2. Install the watch app (from your phone)

F-Droid has no Wear OS client, so the watch app is installed from your phone over
Wi-Fi using **Wear Installer 2**. You don't need a computer.

**You need:** the phone app installed (step 1), the watch paired with the phone,
Google Play services on the phone (phone↔watch sync uses it), and the phone and watch
on the **same Wi-Fi network**.

### a. Download the watch APK onto your phone

Download [`padel-pulse-wear_4.apk`](https://sivivatu.github.io/padel-pulse-beta/wear/padel-pulse-wear_4.apk) (0.1.0-beta.4)
in the phone's browser. It saves to **Downloads**. Don't open it on the phone; it is
a watch-only app and won't install there.

### b. Install Wear Installer 2 on your phone

Install **Wear Installer 2** by Freepoc. It's on Google Play; the
[Wear Installer 2 help page](https://freepoc.org/wear-installer-2-help-page/) links to it
and has screenshots of every step below.

### c. Turn on wireless debugging on the watch

1. On the watch: **Settings → System → About → Versions** (on some watches just
   **About**) and tap **Build number** 7 times until it says you're a developer.
2. Go back to **Settings → Developer options** and turn on **ADB debugging**.
3. Turn on **Wireless debugging** (allow it if asked). Make sure the watch is on Wi-Fi,
   not only Bluetooth. Note the **IP address** shown on this screen.

### d. Pair the phone with the watch (first time only)

1. On the watch: **Developer options → Wireless debugging → Pair new device**. The watch
   shows a **6-digit pairing code** and a **pairing port** (e.g. `192.168.1.40:41235`).
   Keep this screen open.
2. In Wear Installer 2, enter the watch's **IP address**, then open the pairing option
   and type the **pairing code, a space, then the pairing port**, and tap **Done**.
3. Wait for **Pairing successful**. If it doesn't appear, close Wear Installer 2 and try
   again with a fresh code.

### e. Push the watch app

1. Close and reopen Wear Installer 2. Check that the IP and **connection port** match the
   watch's **Wireless debugging** screen (this port is different from the pairing port).
2. Choose the APK option, pick `padel-pulse-wear_4.apk` from **Downloads**, and tap
   **Install**. Approve the debugging prompt on the watch if one appears.
3. Open **Padel Pulse Wear** from the watch's app list.

When you're done, turn **Wireless debugging** off on the watch to save battery. For a
future watch update, download the new APK and repeat steps c and e; pairing usually
only needs repeating if you reset the watch or clear the pairing.

## Troubleshooting

- **Can't connect:** both devices must be on the same Wi-Fi network; mobile hotspots
  and guest networks often block device-to-device traffic. Wake the watch screen, check
  that Wireless debugging is still on, and re-check the IP and port (the port changes
  each time Wireless debugging is toggled).
- **Pairing fails:** generate a new code on the watch and enter it straight away; codes
  expire when you leave the Pair screen.
- **Install fails with a signature or "package conflicts" error:** uninstall any older
  Padel Pulse watch build first (for example a developer build), then install again.
- **Watch doesn't sync with the phone:** both apps must be installed from these signed
  downloads (same package and signing key), and the phone needs Google Play services.

## Alternative: install the watch app from a computer

With Android Platform-Tools 30 or newer and Wireless debugging on (step c):

```sh
adb pair <watch-ip>:<pairing-port>      # enter the 6-digit code when asked
adb connect <watch-ip>:<connection-port>
adb install padel-pulse-wear_4.apk
```

## Verify the downloads

Certificates are published in [`signing-certificates.json`](signing-certificates.json).
Current SHA-256 hashes: phone APK `62f6c53b437e05158cc61d59f6e6aac69bb672586e07478d44fd4a133ab5aecb`, watch APK `d722714867e372eef4f8d8cc9128922681be77609ca54c4208e2aaa182195b1c`
(also on the [install page](https://sivivatu.github.io/padel-pulse-beta/)). The phone and watch APKs
are signed with the same certificate, which Wear OS requires for them to talk to each
other.

This is an unlisted, developer-run beta. Anyone with the link can download it.
