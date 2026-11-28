<p align="center"><img src="extension/icons/icono-128.png" width="96" alt=""></p>

<h1 align="center">Stickers with Sound</h1>

<p align="center">Convert a video, image, or GIF into a <b>sticker with sound</b> and send it from <b>WhatsApp Web</b>.<br>Everything is processed locally in your browser: nothing is uploaded to any server other than WhatsApp.</p>

> **Notice:** Personal, **unofficial** project with no affiliation to WhatsApp or Meta. It uses internal WhatsApp Web functions that can change at any time, and enables WhatsApp's sound sticker feature in your browser. Use at your own risk.

## Fork Enhancements

This fork extends the original [Shirtep/WA-audio-stickers](https://github.com/Shirtep/WA-audio-stickers) project with:
- **ES | EN Language Selector:** Switch between Spanish and English live from the panel header or the log page (defaults to your browser language and remembers your choice).
- **Interactive Video Cropper (Free & 1:1):** Crop videos freely with 8 resize handles or lock to a `1:1` square pixel aspect ratio before encoding.

## Installation

No executable or build step is required: load the `extension` folder directly in a desktop Chromium browser (Chrome, Edge, or Brave). **Does not work in Firefox** or Firefox-based browsers (see [Requirements](#requirements)).

1. Clone or download this repository to a permanent location (for example, `Documents`).
   **Do not delete or move the folder afterward:** the browser loads the extension from that path.
2. Open the extensions page: type `chrome://extensions` in the address bar (in Edge, `edge://extensions`).
3. Enable **Developer mode** (top right):

   <img src="docs/img/paso1-modo-desarrollador.png" alt="Developer mode toggle enabled" width="230">

4. Click **Load unpacked**:

   <img src="docs/img/paso2-cargar-sin-empaquetar.png" alt="Load unpacked button" width="420">

5. Select the `extension` subfolder inside the repository (the folder containing `manifest.json`) and click **Select Folder**. The extension card will appear:

   <img src="docs/img/paso3-extension-instalada.png" alt="Extension card" width="380">

6. Click the puzzle piece icon in the browser toolbar and pin **Stickers con sonido** so its purple icon stays handy.

Screenshots are from Brave; Chrome and Edge look the same with different colors.

**Update:** Pull the latest changes (or replace the `extension` folder) and click the reload (↻) button on the extension card in `chrome://extensions`. Your settings are preserved.

**Uninstall:** Click **Remove** on the extensions page and delete the folder.

## Usage

1. Open [web.whatsapp.com](https://web.whatsapp.com) and open the chat where you want to send the sticker.
2. Click the extension's purple icon. Use the **ES | EN** toggle in the top-right header to switch languages at any time. The panel has three tabs:
   - **Video:** A video with its own sound (steps below).
   - **Image + audio:** A still image with any audio you choose (MP3, M4A, OGG, WAV, or audio extracted from a video). Trim the audio using handles on the waveform; the sticker lasts as long as the selected audio clip.
   - **Video or GIF + audio:** An animation (a muted video or an animated GIF) paired with another audio file. If their durations differ, by default each keeps its own duration (both start together when tapped and finish separately). You can also loop the animation or freeze its last frame until the audio ends. Changing the audio clip does not require recalculating video options.

   In the **Video** tab, there are four steps:
   1. **Video:** Pick a video with sound.
   2. **Clip:** Drag the green handles to set start and end times (the video shows the exact frame, and **−/+** step one frame). Optionally enable **Crop** (`Off` | `Free` | `1:1`) to drag and resize a crop region over the video.
   3. **Format:** Click **Calculate options**. A resolution × fps grid appears with estimated sizes:
      - green: fits;
      - yellow: fits with lower quality;
      - ✕: exceeds 1 MB;
      - ★: recommended.
   4. **Create & send:** Optionally enter a **Pack** and **Author** (shown by WhatsApp below the sticker), create the sticker, check the preview, and send it.
3. On your phone, you can favorite the sent sticker to reuse it later.

## Limits

| | Limit | Reason |
|---|---|---|
| Sticker size | **1 MB** | WhatsApp's server rejects larger files (HTTP 413). |
| Audio size | 1 MB (≈ 10 min) | WhatsApp Web limit for sticker audio. |
| Resolution | 64 to 512 px | WhatsApp uses 512 px. Larger doesn't look better and weighs more. |
| Frame rate | up to 30 fps | WhatsApp only requires each frame to last at least 8 ms. |

The longer the clip, the lower the resolution or fps that fits in 1 MB — the step 3 grid shows what fits before creating anything.

The recipient needs a version of WhatsApp that supports sound stickers. Otherwise, they will see *"You received a message that isn't supported by your version of WhatsApp"* and will need to update WhatsApp.

## Privacy

- All video/audio conversion runs locally in your browser.
- The extension stores a **diagnostic log** locally in your browser with phone numbers masked and no keys. You can view, download, or clear it under *Test tools* in the panel, or by right-clicking the extension icon → *Options*.

## Requirements

- Up-to-date desktop Chrome, Edge, or Brave (uses WebCodecs to encode Opus audio). Other Chromium-based browsers such as Opera or Vivaldi will likely work, though they are untested.
- An active WhatsApp account logged in on WhatsApp Web.

**Does not work in Firefox** or Firefox-based browsers (LibreWolf, Waterfox, Floorp, Zen, Tor Browser…), nor in Safari or mobile browsers.

## Troubleshooting

Check these before reporting an issue; they solve most cases:

1. **Browser says `manifest.json` is missing when loading:** You selected the repo root instead of the `extension/` subfolder. Select the folder that directly contains `manifest.json`.
2. **Extension shows an error or disappeared:** You moved or deleted the folder after loading it. Restore it or remove and load it again.
3. **Clicking the icon does nothing:** Refresh the WhatsApp Web tab (F5). Tabs opened before installing or reloading the extension don't have the scripts injected yet.
4. **Browser is outdated:** Update Chrome/Edge/Brave and try again.
5. **Recipient sees an unsupported message notice:** The sticker was sent properly, but their WhatsApp app needs to be updated from their phone's app store.

## For Developers

- [`docs/como-funciona.md`](docs/como-funciona.md): Technical details on how sound stickers are assembled (protobuf, audio format, limits) and how the extension works.
- [`dev/`](dev/): Test harnesses for conversion without WhatsApp and an audio/video sync calibration video.

## License

Free for **noncommercial use**: you may use, study, modify, and share it, but you may not sell it or use it for commercial gain. Full terms in [`LICENSE.md`](LICENSE.md) ([PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)). Provided as-is, without warranty.

> Required Notice: Copyright Shirtep (https://github.com/Shirtep/WA-audio-stickers)
