<p align="center">
  <img src="assets/icon.png" width="72" height="72" alt="">
</p>

<h1 align="center">Telegram Video Saver</h1>

<p align="center">
  Save a single video or review a channel by date, then download to a folder you choose.
</p>

<p align="center">
  <strong>v1.6.1</strong> &nbsp;·&nbsp; Desktop Chrome 120+ &nbsp;·&nbsp; Telegram Web K
</p>

<p align="center">
  <strong><a href="https://chromewebstore.google.com/detail/telegram-video-saver/moaaaamlnmpjgockhnnnhknfonecemjc">Install Telegram Video Saver from the Chrome Web Store</a></strong>
</p>

<p align="center">
  <a href="https://cyberarchon.github.io/telegram-video-saver/">Website</a> ·
  <a href="https://cyberarchon.github.io/telegram-video-saver/faq.html">FAQ</a> ·
  <a href="https://cyberarchon.github.io/telegram-video-saver/privacy.html">Privacy policy</a> ·
  <a href="https://cyberarchon.github.io/telegram-video-saver/support.html">Get help</a> ·
  <a href="https://cyberarchon.github.io/telegram-video-saver/changelog.html">Release notes</a> ·
  <a href="#support-development">Support development</a>
</p>

<p align="center">
  <a href="assets/02-channel.png"><img src="assets/02-channel.png" width="49%" alt="Channel scan set to the last two weeks"></a>
  <a href="assets/03-progress.png"><img src="assets/03-progress.png" width="49%" alt="Download queue showing progress, speed, time remaining and pause controls"></a>
</p>

## Get started

1. Open [Telegram Video Saver in the Chrome Web Store](https://chromewebstore.google.com/detail/telegram-video-saver/moaaaamlnmpjgockhnnnhknfonecemjc) in desktop Chrome and select **Add to Chrome**.
2. Open [Telegram Web K](https://web.telegram.org/k/) and sign in to Telegram. If the tab was open during installation, refresh it once. Telegram Web A displays a compatibility notice only.

### Save one video

Open the video and click the **download arrow** on the player. You can also open the extension from the Chrome toolbar and select **Open download queue → Save current**. If the button is inactive, start playback and select **Recheck video**.

### Save the last two weeks of channel videos

1. Open the channel, click the extension icon and choose **Review channel videos**.
2. Set **Last** to **2 Weeks** and select **Scan channel**. You can also choose minutes, hours, days, months or **No limit**.
3. Watch the oldest post checked and the oldest matching video found. Choose **Stop scan & review** at any time to keep the results found so far. Scanning alone does not save files.
4. Check the video count, filenames and estimated size. For a batch, **Test first video** saves just one file so you can check it before continuing.
5. Return to **Channel** and select **Choose folder & save** to queue the remaining videos. Choose a dedicated folder when Chrome prompts you.

The scan checks only the open chat, newest posts first. Time filters use the post date in your local time zone. Videos without a reliable post date are skipped when a time filter is active.

> **Keep the same tab, chat and account open.** You can pause and resume supported downloads within that session. Refreshing or closing the tab interrupts unfinished transfers.

## Manage downloads

| Control | What it does |
| --- | --- |
| **Parallel downloads** | Run 1–6 downloads at a time per tab. Additional files wait in the queue. |
| **Queue** | Track bytes saved, speed and estimated time remaining. Pause or cancel one file or the whole batch. |
| **History** | Review up to 500 recent results in this Chrome profile. Remove individual entries or clear the list without deleting saved files. |
| **Logs** | Choose **No logging**, **Normal** or **Debug**. Logging starts off. Choose which optional details to include and where to save the report. |

**What does “verified” mean?** After saving, the extension checks the file size and compares small samples from the beginning and end of the file. This can catch empty or incomplete writes, but it is not a full checksum or a playback test.

## Privacy and responsible use

The extension uses your existing Telegram session. A scan reads message and media information from the open chat. Telegram supplies the videos directly to your browser. The developer does not operate a download server or receive automatic diagnostic reports.

Download history can include filenames and is shared across Telegram accounts in the same Chrome profile. On a shared computer, use a private Chrome profile and a folder only you can access. See the [privacy policy](https://cyberarchon.github.io/telegram-video-saver/privacy.html) for details.

Save only videos you own or have permission to download. Respect chat restrictions and the privacy of people in the videos.

## Get help

Check the [FAQ](https://cyberarchon.github.io/telegram-video-saver/faq.html) or email [Ramesh Babu](mailto:CyberArchon@outlook.com) at **CyberArchon@outlook.com**. Include the extension version, Chrome version, operating system, steps to reproduce the issue and the exact error with personal details removed. No screen recording is needed.

If a report would help, follow the [diagnostic steps](https://cyberarchon.github.io/telegram-video-saver/support.html) and review the file before sharing it privately. **Never post logs publicly or send login codes, cookies, session details, private links or chat content.**

## Support development

If Telegram Video Saver saves you time, you can help me test new releases, fix bugs and keep the extension working as Telegram Web K changes.

**[Support via PayPal](https://www.paypal.me/rameshbabu71)** · PayPal: **@rameshbabu71**

Donations are optional. All features are available without a donation.

Thank you for supporting the project! — Ramesh Babu

---

This repository hosts the public website and documentation for Telegram Video Saver. The extension is an independent project by Ramesh Babu and is not affiliated with or endorsed by Telegram.
