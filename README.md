<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/SparkBridge%20wordmark%20dark.png">
  <img src="assets/branding/SparkBridge%20wordmark%20light.png" width="340" alt="SparkBridge">
</picture>

# Your browser. Your TV. Connected.

<img src="assets/banners/GitHub%20preview.jpg" width="100%" alt="SparkBridge product preview showing casting from Firefox to a TV">

Windows 10 / 11 · Firefox 140+ · Chromecast

[Add to Firefox](https://addons.mozilla.org/firefox/addon/sparkbridge/) · [Download Windows helper](https://github.com/yeawrongperson/SparkBridge/releases/latest/download/SparkBridge-Setup.exe) · [Release notes](https://github.com/yeawrongperson/SparkBridge/releases/latest) · [Report an issue](https://github.com/yeawrongperson/SparkBridge/issues)

**SparkBridge 0.6.4 is publicly available on Firefox Add-ons.** Install the Firefox add-on and the Windows helper to cast.

</div>

---

## From Firefox to the big screen

SparkBridge connects Firefox to your Chromecast over your own network. Cast supported video, audio, a window, or your screen. Open SparkBridge from the toolbar, or enable Hold to Cast to lift a playing video and move it toward the SparkBridge icon.

A lightweight Windows helper connects Firefox to your Chromecast. The helper starts when Firefox needs it, rather than running all the time in the background.

## How it works

### Hold to Cast

<img src="assets/screenshots/Hold%20to%20Cast.webp" width="100%" alt="A held mouse opens a small black hole on a web page. It pulls the playing video in, the video is carried to the top, falls into the toolbar and starts on the TV.">

| Hold | Pull | Carry | Let go |
| :--: | :--: | :--: | :--: |
| <img src="assets/screenshots/Hold%20to%20Cast%201%20Hold.png" width="210" alt="A small black hole draws grains of light out of the video"> | <img src="assets/screenshots/Hold%20to%20Cast%202%20Pull.png" width="210" alt="The video stretches as it is pulled to the mouse"> | <img src="assets/screenshots/Hold%20to%20Cast%203%20Carry.png" width="210" alt="The video is carried up as a small glowing card"> | <img src="assets/screenshots/Hold%20to%20Cast%204%20Let%20go.png" width="210" alt="The video breaks into grains that fall into the toolbar"> |

*Filmed from SparkBridge 0.6.4 with a test video and a stand-in TV.*

### Scroll on your PC, and the TV follows

Turn on Follow as You Scroll under More Options. Each video you scroll to then plays on your TV by itself. It works with YouTube Shorts, Instagram and TikTok, including TikTok lives.

### Cast and control

| Pick up a video | Choose your TV |
| :--: | :--: |
| <img src="assets/screenshots/1%20Pick%20up%20a%20video.png" alt="Lift a playing video towards the toolbar" width="440"> | <img src="assets/screenshots/2%20Choose%20your%20TV.png" alt="Select your Chromecast from the SparkBridge popup" width="440"> |
| **Control playback** | **Watch on your TV** |
| <img src="assets/screenshots/3%20Control%20the%20TV.png" alt="The SparkBridge playback controls" width="440"> | <img src="assets/screenshots/4%20Playing%20on%20your%20TV.png" alt="Video playing on your TV" width="440"> |

*Product illustrations showing the casting experience.*

## Features

- **Hold to Cast:** Lift a playing video and carry it to the top of the page to cast it.
- **1080p or 720p:** Choose up to 30 fps at 1080p or up to 60 fps at 720p.
- **Cast the Next Video:** Keep casting when the next video starts.
- **Follow as You Scroll:** Cast each video you scroll to on YouTube Shorts, Instagram and TikTok. Off until you turn it on.
- **Subtitles:** Cast YouTube and JW Player subtitles when enabled in the player.
- **Playback controls:** Pause, skip, adjust volume, or seek from Firefox.
- **Local connection:** No account, subscription, ads, or tracking.

## Getting started

SparkBridge 0.6.4 is available on Firefox Add-ons. Install both the Firefox add-on and the Windows helper to cast.

1. Download and run [SparkBridge Setup](https://github.com/yeawrongperson/SparkBridge/releases/latest/download/SparkBridge-Setup.exe).
2. [Add SparkBridge to Firefox](https://addons.mozilla.org/firefox/addon/sparkbridge/).
3. Connect your PC and Chromecast to the same local network.
4. Play a supported video, open SparkBridge, choose your TV, and cast.

The Windows installer is not yet code-signed. See the [release notes](https://github.com/yeawrongperson/SparkBridge/releases/latest) for setup instructions and SHA-256 checksums.

### System requirements

| Component | Requirement |
| :-- | :-- |
| Operating system | Windows 10 or 11, 64-bit |
| Browser | Firefox 140 or newer |
| Casting device | Chromecast-compatible receiver |
| Network | PC and Chromecast on the same local network |

## Privacy and compatibility

SparkBridge is designed to cast locally. It does not require an account or send your media to Zeigler Studios. Windows may ask for private-network access when the helper first streams converted media to your TV.

Copy-protected content, including many subscription streaming services, is not supported. Window and screen sharing sends the picture without sound. Compatibility may vary by website, media format, and receiving device.

See the [latest release notes](https://github.com/yeawrongperson/SparkBridge/releases/latest) for known issues.

## Support

Found a problem or have a suggestion? Please open an [issue](https://github.com/yeawrongperson/SparkBridge/issues). Include your Windows and Firefox versions, Chromecast model, and a brief description of what happened.

## Credits

SparkBridge is developed by **Zeigler Studios**. It is an independent project and is not affiliated with or endorsed by Mozilla or Google. Firefox and Chromecast are trademarks of their respective owners.

The Windows helper uses FFmpeg for supported media conversion. The corresponding FFmpeg and x264 source archive is available alongside the installer in [Releases](https://github.com/yeawrongperson/SparkBridge/releases/latest).
