# fdroidclient-apk-next

🇺🇸 **[English (US)](README.en-US.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇨🇳 **[简体中文](README.zh-CN.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇫🇷 **[Français](README.fr-FR.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇪🇸 **[Español](README.es-ES.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇯🇵 **[日本語](README.ja-JP.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇷🇺 **[Русский](README.ru-RU.md)** &nbsp;&nbsp;|&nbsp;&nbsp; 🇰🇷 **[한국어](README.ko-KR.md)**

F-Droid stopped publishing client APKs on GitHub. This repo keeps the door open.

I'm a middle school student in China, and I want to say this honestly: my technical skills are still limited. I can't patch F-Droid's code, I can't add features, and there are plenty of things in this world of free software that are way above my head. But I've fallen in love with what open source stands for — the idea that software can be free, transparent, and built by strangers helping strangers, just because it's the right thing to do. That idea made me want to give something back, in whatever small way I could.

Here's the part I can play: F-Droid's home is on GitLab, and they no longer publish new releases on GitHub. When the official site or GitLab is unreachable — which happens a lot from where I am — people simply have no way to get the latest client. If you can't even install the store, you never get to meet the thousands of FOSS apps behind it. That felt wrong to me, especially for people like me: students, curious kids, anyone just starting out and trying to learn. So this repo is my answer. I mirror every new official signed F-Droid Android client here, exactly as F-Droid builds and signs it — no modifications, no repackaging, ever. Think of it as an extra door: one more place for the people who can't get through the front one.

## What's in every release

Every time a new official client drops, I upload **two core files, every single time** — plus one official key, kept alongside them for anyone who wants to verify a little deeper:

- `F-Droid_<version>.apk` — the official client, untouched
- `F-Droid_<version>.apk.sha256.txt` — a plain text file with the **file hash** of that exact APK
- `f-droid.org-signing-key.gpg` — the official GPG public key, for advanced release-chain checks (see below)

That `.sha256.txt` is just a text file. Open it on any phone and you'll see one line: the SHA-256 of this build. I keep it as `.txt` on purpose — no fancy no-extension tricks, so it opens on any device and beginners can actually read it.

## About that `.sha256.txt` file (please read this part)

**The hash inside the `.txt` is the APK file's own hash. It is NOT the signing certificate fingerprint. Two completely different things.**

- Every APK build is different, so **this file hash changes with every version.** That's normal — a new version means a new hash.
- It only proves the download wasn't corrupted in transit. **It does not prove who signed the package.**
- To prove it's really F-Droid's official package, you check the certificate separately (see the next section).

Quick check on most computers:

```sh
sha256sum -c F-Droid_*.apk.sha256.txt
