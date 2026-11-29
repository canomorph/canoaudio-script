# CanoAudio Universal Equalizer

**A lightweight browser userscript that adds a customizable 10-band equalizer and independent Bass, Mid, and Treble controls to web audio and video playback.**

CanoAudio provides a compact, draggable control panel with audio presets, multilingual interface options, and light, dark, or automatic themes.

| Download | Suggested userscript manager |
| --- | --- |
| GreasyFork | [Download directly for extension](https://greasyfork.org/tr/scripts/608086-canoaudio-universal-equalizer-script) |
| Release | [Download]([https://chromewebstore.google.com/](https://github.com/canomorph/canoaudio-script/releases)) |

## Screenshots
<img width="300" alt="Ekran görüntüsü 2026-11-29 162707" src="https://github.com/user-attachments/assets/90d48c11-3f24-49eb-b1c3-4ed821d2b6f9" />
<img width="300" alt="Ekran görüntüsü 2026-11-29 162747" src="https://github.com/user-attachments/assets/3c60bc74-f928-4591-b5e9-78290f67c668" />

## Features

- **10-band graphic equalizer** with these frequency bands:
  - 31 Hz
  - 62 Hz
  - 125 Hz
  - 250 Hz
  - 500 Hz
  - 1 kHz
  - 2 kHz
  - 4 kHz
  - 8 kHz
  - 16 kHz
- **Independent Bass, Mid, and Treble controls**:
  - Bass: 100 Hz
  - Mid: 1 kHz
  - Treble: 9 kHz
  - Tone controls work independently of the 10-band equalizer.
- **Adjustable gain:** each EQ band and tone control ranges from -12 dB to +12 dB.
- **Separate processing switches** for:
  - Master audio processing
  - 10-band equalizer
  - Bass / Mid / Treble controls
- **Built-in EQ presets:**
  - Flat
  - Bass Boost
  - Vocal
  - Treble Boost
  - Rock
- Presets change only the 10-band EQ. They do not modify the independent Bass, Mid, or Treble settings.
- **Six interface languages:** English, Turkish, German, Spanish, French, and Chinese. The interface initially follows the browser language when it is supported.
- **Three appearance modes:** Light, Dark, and Auto (follows the operating system/browser color preference).
- **Compact floating panel** that remains vertically centered on the screen.
- **Draggable launcher** on the right edge of the browser window.
- The launcher slides partly out of view after five seconds of inactivity on startup, and after the panel is closed. Hover over it to reveal it.
- **Automatic settings persistence:** preferences are saved by the userscript manager when its storage API is available, with a page-local storage fallback.
- **Responsive interface** designed to fit smaller browser windows.
- Uses the browser's **Web Audio API** to process supported page audio and video playback.
- Includes a warning indicator for EQ boosts of +6 dB or higher, which may increase output level and distortion risk.

## Compatibility

CanoAudio is a userscript, not a standalone browser extension. You need a userscript manager installed in a supported browser.

### Recommended setup

Use **Tampermonkey**. The script is written and tested around the Tampermonkey userscript environment and uses its `GM_getValue` and `GM_setValue` storage APIs when available.

| Browser | Suggested userscript manager | Others |
| --- | --- | --- |
| Google Chrome | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |
| Microsoft Edge | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |
| Brave | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |
| Opera | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |
| Mozilla Firefox | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |
| Safari | Tampermonkey | Violentmonkey, ScriptCat, Userscripts, Greasemonkey |

Availability and installation steps for browser extensions can change. If Tampermonkey is not offered for your browser/version, check the manager's official website or your browser's extension store.

### Other userscript managers

Other managers, such as Violentmonkey or Greasemonkey, may be able to run the script because it includes a `localStorage` fallback. However, userscript managers differ in their metadata handling, sandbox behavior, and Web Audio integration. Tampermonkey is the recommended option; compatibility with other managers is not guaranteed.

## Installation

### 1. Install a userscript manager

Install Tampermonkey for your browser:

- **Chrome:** find Tampermonkey in the [Chrome Web Store](https://chromewebstore.google.com/).
- **Edge:** find Tampermonkey in [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/).
- **Firefox:** find Tampermonkey in [Firefox Browser Add-ons](https://addons.mozilla.org/firefox/).
- **Brave:** install the Chrome-compatible Tampermonkey extension from the Chrome Web Store. Brave may ask you to confirm that you want to add an extension from that store.
- **Opera:** use the Opera add-ons catalog or the installation method supported by your Opera version.
- **Safari:** check the App Store and Tampermonkey's official instructions for your Safari version.

After installation, make sure the userscript manager is enabled.

### 2. Add CanoAudio

There are two ways to install the script.

**Option A — Install from a GitHub release or raw script link**

If the project publishes a `.user.js` file or a direct raw userscript URL:

1. Open the raw `.user.js` link in your browser.
2. Your userscript manager should recognize it and display an installation page.
3. Review the script and choose **Install**.

**Option B — Install manually**

1. Open the Tampermonkey extension menu.
2. Select **Create a new script** (the wording may vary by version).
3. Remove the template code from the editor.
4. Open the CanoAudio userscript source file from this repository.
5. Copy the complete script, starting at `// ==UserScript==` and ending at `})();`.
6. Paste it into the Tampermonkey editor.
7. Save the script (`Ctrl + S` on Windows/Linux, or use the editor's Save command).
8. Confirm that CanoAudio is enabled in the userscript dashboard.

### 3. Open a website with audio or video

Visit a website that plays audio or video in the browser. The CanoAudio launcher should appear along the right edge of the page. Click it to open the equalizer panel.

If it does not appear, check that:
- Tampermonkey is enabled.
- CanoAudio is enabled in the Tampermonkey dashboard.
- The current website is not excluded by the browser or userscript manager.
- The page has been refreshed after installation.

#### Access to local files

The script metadata also includes a `file:///*` match for local HTML files. To use CanoAudio on local files, your browser may require you to enable **Allow access to file URLs** (or an equivalent permission) in the userscript manager's extension settings. This permission is not needed for ordinary websites.

## How to use

### Open and close the panel

1. Find the orange CanoAudio launcher on the right edge of the page.
2. Click it to open the control panel.
3. Click the **×** button, click the launcher again, press **Esc**, or click outside the panel to close it.

The panel stays vertically centered on the screen. Moving the launcher does not move the panel.

### Move the launcher

1. Press and hold the orange launcher.
2. Drag it up or down along the right edge.
3. Release it at the desired position.

The launcher can be repositioned to avoid covering website controls. After a period of inactivity, it slides partly off-screen. Move the pointer over the visible part to reveal it.

### Enable or disable audio processing

The panel has three switches:

- **Audio processing:** master switch for CanoAudio processing.
- **10-band Equalizer:** enables or bypasses the graphic EQ.
- **Bass / Mid / Treble:** enables or bypasses the independent tone controls.

You can disable either EQ section without changing its saved slider values. The master switch disables CanoAudio processing as a whole.

### Adjust the 10-band equalizer

1. Expand the **10-band Equalizer** section if it is collapsed.
2. Move a frequency slider to increase or reduce that frequency range.
3. Read the value shown beside the slider; values are displayed in dB.
4. Changing an EQ slider automatically enables the 10-band EQ section.

The available range for each band is **-12 dB to +12 dB**.

### Adjust Bass, Mid, and Treble

1. Expand **Independent Bass / Mid / Treble**.
2. Adjust Bass, Mid, or Treble independently.
3. Changing one of these sliders automatically enables the tone-control section.

These controls are separate from the 10-band EQ. Adjusting an EQ preset will not overwrite your Bass, Mid, or Treble values.

### Choose an EQ preset

Open the preset menu and select one of the available options:

| Preset | General effect |
| --- | --- |
| Flat | Resets the 10 EQ bands to 0 dB |
| Bass Boost | Emphasizes lower frequencies |
| Vocal | Emphasizes the vocal presence range |
| Treble Boost | Emphasizes higher frequencies |
| Rock | Applies a broad, shaped EQ curve |

Presets affect only the 10-band equalizer. They enable the master processing and 10-band EQ switches, but leave Bass / Mid / Treble values unchanged.

### Change language and theme

Use the selectors in the panel header:

- **Language:** English, Türkçe, Deutsch, Español, Français, or 中文.
- **Theme:** Auto, Light, or Dark.

Your choices are saved and restored on subsequent pages when userscript storage is available.

### Reset settings

Select **Reset** to restore the default settings, including neutral EQ and tone values, enabled processing switches, and the default theme/language preferences.

## Audio processing notes and limitations

- CanoAudio uses the browser's Web Audio API and works with page audio/video elements that can be connected to a Web Audio processing graph.
- It is designed for browser-based playback. It does not modify system-wide audio, other desktop applications, or audio played outside the browser.
- Some websites use protected, cross-origin, DRM-controlled, or custom audio pipelines that may prevent audio from being captured or processed. Behavior can therefore vary by website.
- Browser autoplay policies may restrict audio contexts until the user interacts with the page.
- The script cannot guarantee compatibility with every website, player, browser version, or userscript manager.
- EQ boosts can increase output volume and may cause clipping or distortion. The interface highlights boosts at **+6 dB and above** as a caution; this is a warning, not a limiter.
- CanoAudio does **not** include an automatic limiter or clipping protection. Reduce gain if the sound becomes distorted or unexpectedly loud.

## Privacy

CanoAudio does not include an account system or a remote service requirement. Its settings are stored locally through the userscript manager's storage API when available, with a `localStorage` fallback. The script does not need a CanoAudio account to operate.

## Troubleshooting

**The launcher does not appear**
- Check that the userscript manager and CanoAudio are enabled.
- Refresh the page.
- Check whether the site is excluded from userscript execution.
- Open the userscript manager's dashboard and check for script errors.

**The launcher is mostly hidden**
- Move the pointer over the visible orange edge to reveal it.
- Click the revealed launcher to open the panel.

**The panel or controls do not affect the sound**
- Confirm that the master Audio processing switch is enabled.
- Confirm that the relevant EQ or tone section is enabled.
- Try refreshing the page and starting playback again.
- Test another website to determine whether the player uses a compatible audio path.

**Settings do not persist**
- Check that the userscript manager is allowed to store data and that browser privacy settings are not clearing extension data.
- If using a different userscript manager, its storage and sandbox behavior may differ.

**Local HTML files are not supported**
- Enable the userscript manager's permission to access file URLs in the browser's extension settings, then reload the local page.

## Project information

- **Project:** CanoAudio Universal Equalizer
- **Developer:** Canomorph Creative

## License
MIT-License
