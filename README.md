# 🎬 Stream Clipper: Browser Extension (v2.6.0, Beta)

> **🧪 Beta:** Stream Clipper is in beta testing. Expect bugs and rough edges, and features
> may change between versions. If something breaks (a stream won't load, a clip comes out
> wrong, an upload fails), please report it with the browser, the platform, and the stream
> link if you can.

Clip live streams from **YouTube, Twitch, Kick, TikTok and Rumble** right in your browser:
rewind buffer, quality picker, MP4 download and one-click uploads to Catbox, qu.ax and Videy.
No server, no yt-dlp, no FFmpeg. Everything runs on your own computer.

This repo ships ready-to-load builds, so you can install them through your browser's
**developer mode** without going through an extension store.

| File | What it is |
|---|---|
| `stream-clipper-chrome-v2.6.0.zip` | Chrome / Edge / Brave / Opera / Vivaldi build (Manifest V3) |
| `stream-clipper-firefox-v2.6.0.zip` | Firefox 128+ build |
| `clipper-main-full-v2.6.0.zip` | Full source: server version plus `extension/` source, build script and tests |

---

## Install in developer mode

### Chrome (116+)

1. Download `stream-clipper-chrome-v2.6.0.zip`.
2. **Unzip it into a folder you'll keep**, for example `Documents/stream-clipper`.
   Chrome loads the extension from this folder every time it starts, so don't delete or move it.
   `manifest.json` must be directly inside the folder you pick, not in a subfolder.
3. Go to `chrome://extensions`.
4. Turn on **Developer mode** (toggle, top right).
5. Click **Load unpacked** and select the unzipped folder.
6. Click the puzzle-piece icon in the toolbar and **pin** Stream Clipper.

### Microsoft Edge

1. Unzip `stream-clipper-chrome-v2.6.0.zip` into a folder you'll keep.
2. Go to `edge://extensions`.
3. Turn on **Developer mode** (left sidebar, bottom).
4. Click **Load unpacked** and select the folder.
5. Open the Extensions (puzzle-piece) menu and click the eye icon to show it in the toolbar.

### Brave

1. Unzip `stream-clipper-chrome-v2.6.0.zip` into a folder you'll keep.
2. Go to `brave://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the folder, then pin it from the puzzle-piece menu.

### Opera / Opera GX

1. Unzip `stream-clipper-chrome-v2.6.0.zip` into a folder you'll keep.
2. Go to `opera://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and select the folder, then pin it from the cube icon in the toolbar.

### Vivaldi

1. Unzip `stream-clipper-chrome-v2.6.0.zip` into a folder you'll keep.
2. Go to `vivaldi://extensions`, turn on **Developer mode** and click **Load unpacked**.

> **Heads-up for Chromium browsers:** on startup Chrome may show a
> *"Disable developer mode extensions"* notice. Close it with the X and don't click **Disable**.
> The extension keeps working.

### Firefox (128+)

Firefox only installs unsigned extensions temporarily, so pick one of these:

**Option A: Temporary install (any Firefox, quickest)**

1. Go to `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `stream-clipper-firefox-v2.6.0.zip` (no need to unzip). You can also pick `manifest.json` from an unzipped copy.
4. The add-on stays until Firefox restarts. Repeat these steps after each restart.

**Option B: Permanent unsigned install (Firefox Developer Edition, Nightly or ESR only)**

1. Go to `about:config`, search for `xpinstall.signatures.required` and set it to `false`.
2. Rename `stream-clipper-firefox-v2.6.0.zip` to `stream-clipper-firefox-v2.6.0.xpi`.
3. Go to `about:addons`, click the ⚙ gear → **Install Add-on From File…** and pick the `.xpi`.

Regular release Firefox ignores this setting. There, use Option A or Option C.

**Option C: Signed and permanent (regular Firefox)**

1. Sign in at [addons.mozilla.org/developers](https://addons.mozilla.org/developers/).
2. Submit `stream-clipper-firefox-v2.6.0.zip` and choose **On your own** (unlisted).
3. Mozilla signs it, usually within minutes. Download the `.xpi` and open it in Firefox to install.
   (The build passes `web-ext lint` with 0 errors and 0 warnings.)

> On first use, Firefox may show a **Grant access** button in the clipper. Click it so the
> extension can reach the stream sites and upload hosts.

---

## Build from source (optional)

Do this if you've changed the code and want fresh zips.

```bash
unzip clipper-main-full-v2.6.0.zip
cd clipper-main/extension
node build.js        # needs Node.js and the `zip` command
```

Output goes to `extension/dist/`:

- `dist/chrome/` and `dist/firefox/`: unpacked folders. Point **Load unpacked** (Chromium)
  or **Load Temporary Add-on** (Firefox, pick `manifest.json`) straight at these.
- `dist/stream-clipper-chrome-v<version>.zip` and `dist/stream-clipper-firefox-v<version>.zip`.

The Firefox manifest is generated from the Chrome one by `build.js`, so only edit `extension/manifest.json`.

## Updating to a new version

- **Chromium browsers:** replace the files in your extension folder with the new unzipped build,
  then click the **↻ reload** icon on the extension's card in the extensions page.
  (Or **Remove** it and **Load unpacked** again. Your settings may reset if you remove it.)
- **Firefox temporary install:** click **Reload** in `about:debugging`, or remove it and load the new zip.
- **Firefox .xpi install:** install the new `.xpi` over the old one.

---

## Using it

1. Open a live stream and click the ✂ toolbar icon.
2. Pick a length (30s / 60s / 90s / 120s) and hit **Clip Video**, or click **Open Clipper** and paste a link or username.
3. In the clipper, drag the pink window on the timeline to go back in time, then press **Clip** (or `C`).
4. Play, **Download**, or upload the clip to Catbox, qu.ax or Videy from the **Clips** panel.

**Shortcut:** `Alt+Shift+C` clips the last 30 seconds of the current tab. You can change it at
`chrome://extensions/shortcuts` (Chromium) or `about:addons` → ⚙ → **Manage Extension Shortcuts** (Firefox).

Keep the clipper tab open while it records. Closing it stops the recording.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Manifest file is missing or unreadable" | You selected the wrong folder. Pick the one that has `manifest.json` directly inside it. |
| Extension vanished after a restart (Firefox) | Temporary add-ons are removed on restart. Use Option B or C above. |
| Extension stopped working (Chromium) | The unzipped folder was moved or deleted. Put it back, or load it again. |
| Icon isn't in the toolbar | Pin it from the puzzle-piece (Extensions) menu. |
| Kick / Twitch stream won't load | Open the stream in a normal tab first, then try again. The clipper can reuse that tab to get past Cloudflare. |
| Clip won't import into an editor | Run `ffmpeg -i clip.mp4 -c copy fixed.mp4` to rewrap it losslessly. |

## Permissions

`storage` (settings), `scripting` (Cloudflare tab fallback), `contextMenus` (right-click
*Clip this stream*), `activeTab` (reading the current tab's URL). Host access is limited to the
five stream platforms, their video CDNs and the three upload hosts. There is no analytics and
nothing is sent anywhere else.

## License

GPL-3.0. See [LICENSE](LICENSE). Bundled mux.js and hls.js are Apache-2.0; the Barlow fonts are SIL OFL 1.1.
