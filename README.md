<div align="center">

<img src="docs/assets/hero.svg" alt="Jay TV: only what you choose" width="100%">

<br>

[![Download APK](https://img.shields.io/badge/Download-Jay--TV.apk-FFD21F?style=for-the-badge&logo=android&logoColor=0B1F3A)](https://github.com/barigalasunil/Jay-YT-TV/releases/latest)
[![Website](https://img.shields.io/badge/Website-Jay%20TV-38BDF8?style=for-the-badge&logoColor=white)](https://barigalasunil.github.io/Jay-YT-TV/)
[![Suggest content](https://img.shields.io/badge/Suggest-a%20channel-0B1F3A?style=for-the-badge)](https://github.com/barigalasunil/Jay-YT-TV/issues/new/choose)

![Platform](https://img.shields.io/badge/platform-Android%20TV-3DDC84?logo=android&logoColor=white)
![Built on SmartTube](https://img.shields.io/badge/built%20on-SmartTube-red)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

> ### 🚫 **SHORTS ARE NOT SHOWN ANYWHERE IN THIS APP.**
> **No Shorts shelf, no Shorts channel tab, and Shorts links are refused.** Jay TV hides and blocks Shorts using YouTube's own flags. If you ever see one slip through, please [open an issue](https://github.com/barigalasunil/Jay-YT-TV/issues/new/choose) so it can be fixed.

---

## ✨ What is Jay TV?

**Jay TV** is a locked-down YouTube player for **Android TV**. It shows **only** the channels, songs and scenes that *you* put on a list, and nothing else.

- 🔎 **No search.** There is nothing to type into.
- 🩳 **No Shorts.** Hidden and blocked.
- 🎯 **No recommendations.** There is no rabbit hole to fall into.
- 🔄 **Edit the list from anywhere.** Change one file on GitHub and the TV picks it up the next time the app starts. No rebuild, no cable.

It started as a way to give a child YouTube without the parts of YouTube that are a problem, because the official kids app is no longer good enough. It is also useful for adults (see [Not only for kids](#-not-only-for-kids)).

## 🧭 How it works

```mermaid
flowchart LR
    A["links.txt<br/>or Run-workflow form"] -->|GitHub Action| B["channels.json<br/>your allow-list"]
    B -->|read at app start| C["📺 Jay TV<br/>Songs · Scenes · Channels"]
    D["Code, name or image change"] -->|GitHub Action| E["Signed Jay-TV.apk<br/>in Releases"]
    E -->|in-app update| C
```

There are two kinds of change, and they behave differently:

| You change | What happens | Reinstall the app? |
|---|---|---|
| `channels.json` or `links.txt` (the list) | The TV reads the list from GitHub at every app start | **No** |
| App name, icon, banner, logo, or Java code | GitHub Actions builds and signs a new APK and publishes a Release | **Update in the app** (it offers it) |

## 📥 Download

1. Open the [**latest release**](https://github.com/barigalasunil/Jay-YT-TV/releases/latest) and download **`Jay-TV.apk`**.
2. Put it on your Android TV (USB stick, `adb install`, or a file-manager app).
3. Open **Jay TV**. Later updates are offered inside the app.

## 📺 What is on the list right now

This table is generated from [`channels.json`](channels.json) by a GitHub Action. Do not edit it by hand.

<!-- CHANNELS:START -->
_The channel table will appear here after the next run of the "readme-table" workflow._
<!-- CHANNELS:END -->

**Want to add a channel?** Please [suggest one](https://github.com/barigalasunil/Jay-YT-TV/issues/new/choose). Only genuinely kid-friendly channels will be added to this shared list, and anything that isn't gets kept far away from our kids.

## 🚀 Make your own (quick start)

> **Fork this repo, not SmartTube.** Everything here (the Actions, scripts and branding) lives in this repository.

1. **Fork** this repo to your GitHub account.
2. In `AllowList.java`, change the GitHub repo name (`barigalasunil/Jay-YT-TV`) to yours so the TV reads **your** `channels.json`.
3. Replace the contents of `channels.json` with your own list (or start empty and use `links.txt`).
4. Create a signing key with `scripts\setup-signing.ps1` (needs the GitHub CLI `gh`). **Back up the keystore and never commit it.**
5. Run the **build** workflow in the Actions tab. A signed APK appears under Releases.
6. Install the APK on your TV.

## ➕ Managing the list

Three ways, all ending up in `channels.json`:

**1. Paste links into `links.txt`** and push. A GitHub Action looks the links up and merges them in.

```text
[songs]
https://www.youtube.com/watch?v=XXXXXXXXXXX
Baby shark | https://www.youtube.com/watch?v=YYYYYYYYYYY

[scenes]
https://www.youtube.com/watch?v=ZZZZZZZZZZZ

[channels]
https://www.youtube.com/@SomeKidFriendlyChannel
```

- Headers: `[songs]`, `[scenes]`, `[channels]`.
- Per-line prefixes also work: `song:`, `scene:`, `channel:`.
- A custom name goes before a pipe: `Name | link`.
- Lines starting with `#` are notes.

**2. Use the form.** Go to **Actions → Update channels → Run workflow**, pick song / scene / channel, paste the link and (optionally) a name.

**3. Edit `channels.json` directly** on github.com.

How merging behaves:

- New items are **added on top**; existing rows are never overwritten. (Change `NEWEST_FIRST` in `scripts/links_to_json.py` to put them at the bottom.)
- If `channels.json` can't be read (broken JSON, odd encoding), the script **stops and leaves it untouched**.
- Placeholder lines like `PUT_..._HERE` are dropped. **Shorts links are refused.**

## 🎨 Customising

| What | Where | Needs a rebuild? |
|---|---|---|
| App name (also names the APK) | `branding/app_name.txt` | Yes, automatic via Actions |
| App icon | `branding/icon.png` | Yes |
| TV home-screen banner | `branding/banner.png` | Yes |
| In-app logo | `branding/logo.png` | Yes |
| Channels, songs, scenes | `channels.json` / `links.txt` | **No** |
| Lock-down switches | `LOCKDOWN`, `ALLOW_UNKNOWN_CHANNEL` in `AllowList.java` | Yes |

Ready-made Jay TV artwork is in [`docs/assets/app`](docs/assets/app): `icon-512.png` and `banner-1280x720.png`. To use it, copy them over `branding/icon.png` and `branding/banner.png` and push.

**Themes:** the app uses SmartTube's dark colour schemes. There is no light theme, which suits a TV in a dim room.

## 🧑 Not only for kids

Jay TV is just as useful for grown-ups who follow a few YouTube channels and want **those and nothing else**. Some ideas:

- 📚 Study and lecture channels, with no distractions before an exam
- 🎙️ A favourite podcast or talk channel on the big screen
- 🍳 Cooking, 🧘 yoga or 🏋️ workout channels
- 🙏 Devotional music and bhajans for the family
- 👵 A simple "just these channels" TV for grandparents

Have another idea? [Share it](https://github.com/barigalasunil/Jay-YT-TV/issues/new/choose).

## 🛟 Troubleshooting

| Problem | Try this |
|---|---|
| New links don't show on the TV | Fully close and reopen the app (the list is read at start). Check the Action run succeeded. |
| An Action run says "could not read channels.json" | The file isn't valid JSON. Restore it from git history; the script deliberately left it alone. |
| `git push` is rejected | The Action committed first. Run `git pull --rebase --autostash`, then push again. |
| A Short appears | Please report it with the video link. |

## 🔒 Safety notes

- Jay TV is built from the open-source SmartTube code, and **you build it yourself** in your own GitHub Actions, so you can read every change.
- **Never commit** `*.jks`, `keystore.properties` or `kidtube-passwords.txt`. They are in `.gitignore`. Back up your keystore: without it you cannot publish updates that install over the old app.
- Jay TV is not a replacement for supervision. It narrows what is shown; it can't judge every video on an allowed channel.

## 🗂️ Project layout

```text
branding/            app name, icon, banner, logo
channels.json        the allow-list (read by the TV)
links.txt            paste links here (header notes inside)
scripts/             links_to_json.py, update_readme_table.py, apply_branding.py, signing helpers
.github/workflows/   build, update-channels, readme-table
.github/ISSUE_TEMPLATE/   "suggest content" form
docs/                landing page + logo, loader and social images
smarttubetv/ ...     SmartTube sources (modified)
```

## 🧱 Built with

| | |
|---|---|
| [SmartTube](https://github.com/yuliskov/SmartTube) | The Android TV YouTube client this app is forked from |
| Java, Gradle, Android Leanback | The app itself |
| GitHub Actions and Releases | Building, signing, publishing and in-app updates |
| Python + Pillow | Link processing, README table, branding |
| YouTube oEmbed | Looking up titles for pasted links |
| Claude (AI assistant) | Helped write and review the code and docs |

## 🙏 Credits

Huge thanks to **[Yuriy Liskov (@yuliskov)](https://github.com/yuliskov)** and the SmartTube contributors. Jay TV is a modified fork of [SmartTube](https://github.com/yuliskov/SmartTube) and would not exist without their work. This is an independent project, **not affiliated with YouTube, Google or the SmartTube authors**. Please support the original project too.

## 📄 Licence

[MIT](LICENSE), the same as SmartTube. The original copyright notice is kept.

<div align="center"><sub>Made with ❤️ for little viewers.</sub></div>
