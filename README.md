<p align="center">
  <a href="README.ar.md">العربية</a> · <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="images/icon.png" width="112" height="112" alt="Telltrace icon">
</p>

<h1 align="center">Telltrace</h1>

<p align="center">
  <b>Check iPhones and Android phones for traces of known spyware.</b><br>
  Powered by MVT, the <a href="https://docs.mvt.re/">Mobile Verification Toolkit</a>
  created by Amnesty International's Security Lab. No Terminal needed.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Mac_App_Store-coming_soon-0071e3?style=for-the-badge&logo=apple&logoColor=white" alt="Mac App Store: coming soon">
  <a href="EULA.md"><img src="https://img.shields.io/badge/license-EULA-orange?style=for-the-badge" alt="License: Telltrace EULA"></a>
</p>

<p align="center">
  <img src="images/setup.png" width="80%" alt="Telltrace's Setup screen">
</p>

## ⬇️ Get Telltrace

<img src="https://cdn.simpleicons.org/apple/000000/ffffff" width="18" height="18" alt=""> **Coming to the Mac App Store.** macOS 13 Ventura or newer, Apple silicon.
MVT comes built in, and the App Store keeps it up to date.

Telltrace is only available from the Mac App Store. There are no downloads here.

## 🚀 Get started

1. Nothing else to install: MVT is built into the app.
2. **Indicators** → **Download All**. Indicators are lists of known spyware
   traces from [mvt-indicators](https://github.com/mvt-project/mvt-indicators),
   [Amnesty International](https://github.com/AmnestyTech/investigations) and
   [Echap](https://github.com/AssoEchap/stalkerware-indicators).
3. Back up the phone and run a check, as below.

<details>
<summary><b>📱 Check an iPhone</b></summary>

1. Connect the iPhone with a cable, unlock it, and tap **Trust** if it asks.
2. Make an encrypted backup: select the iPhone in Finder, tick
   **Encrypt local backup**, set a password and press **Back Up Now**.
3. Open **Decrypt Backup**, choose the backup and press **Decrypt**, then
   **Check Decrypted Backup**.
4. Choose a **Results folder** and press **Run Check**.

If the iPhone's backups were already encrypted, use the password you set
back then.

<p align="center"><img src="images/check-backup.png" width="80%" alt="Checking an iPhone backup"></p>
</details>

<details>
<summary><b>🤖 Check an Android phone</b></summary>

On the phone, turn on **Developer options**: tap **Build number** seven
times in **Settings → About phone**.

No cable needed:

1. In **Developer options**, tap **Take bug report**, then **Full report**.
2. When the phone says it's ready, tap the notification and send the .zip
   to your Mac (AirDrop, Quick Share, a cable or a message to yourself).
3. Open **Get a Bug Report**, press **Check the Newest in Downloads**, then
   **Run Check**.

</details>

<details>
<summary><b>🔎 Read the results</b></summary>

- Alerts are sorted by severity, from **Critical** to **Info**. Click one to
  see what triggered it.
- **Timeline** shows every dated event, with the ones at the time of an
  alert highlighted.
- **Export Report** saves a PDF or web page to keep, or to send to someone
  who helps you.

<p align="center"><img src="images/results.png" width="80%" alt="The Results screen"></p>
</details>

> [!IMPORTANT]
> **No alerts doesn't mean a phone is clean.** Public indicators miss new
> and targeted attacks. If you're worried, get expert help from
> [Amnesty International's Security Lab](https://securitylab.amnesty.org/get-help/?c=mvt_docs)
> or [Access Now's Digital Security Helpline](https://www.accessnow.org/help/).
> Only check a phone with the consent of its owner.

## ✨ What's inside

| | |
|---|---|
| 📲 **Get the data easily** | Check an iPhone backup made in Finder, or an Android phone from a bug report it makes itself. |
| 🧭 **Guided checks** | Every MVT check as a simple form, with live, color-coded output. |
| 🛡️ **Fresh indicators** | Warns when indicators are a week old, and can update them before each check. |
| 📊 **Clear results** | Alerts by severity, a timeline, and a report to share. |
| 🔔 **Stays out of the way** | A notification when a long check ends. |
| 🌗 **Light and dark** | Follows your system, or pick one. |

## ❤️ Support

If Telltrace helps you, you can support it on
[Patreon](https://patreon.com/Dossary) or [Ko-fi](https://ko-fi.com/2b4g10/10).
Found a security problem? See [SECURITY.md](.github/SECURITY.md).

## 📄 License

Telltrace is Copyright © 2026 2B-4G10, licensed under the
[Telltrace End User License Agreement](EULA.md). Earlier versions keep the
license they were released under.

MVT, the engine inside, is Copyright © 2021-2026 The MVT Authors under the
[MVT License 1.1](LICENSE-MVT); its source is at
[mvt-project/mvt](https://github.com/mvt-project/mvt). Credits for artwork
and trademarks are in [NOTICE](NOTICE), and the app lists every bundled
component's license under **Licenses**.

Telltrace (called MVT GUI before version 4.0.3) is an independent app. It
is not affiliated with or endorsed by Amnesty International or the MVT
project.

<p align="center"><sub>Made by <a href="https://github.com/2B-4G10">2B-4G10</a></sub></p>
