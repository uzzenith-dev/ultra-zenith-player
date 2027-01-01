<p align="center"><img src="assets/zenith-mark.png" alt="Ultra Zenith Player official logo" width="210"></p>
<h1 align="center">Ultra Zenith Player</h1>
<p align="center"><strong>Free media player for planned mobile and TV editions; may include nonintrusive Google ads in the future.</strong></p>
<p align="center">AI tools were used as an additional reference when researching solutions to some technical issues.</p>
<p align="center"><a href="https://github.com/uzzenith-dev/ultra-zenith-player-ar">العربية</a> · English</p>
<p align="center"><strong>Download 6-hour Android Trial APK — Coming soon</strong><br>Not available yet</p>
<p align="center"><strong>Windows x64 · Microsoft Store — Coming soon</strong><br>Not available yet</p>
<p align="center"><a href="#website">Website</a> · <a href="#download">Download</a> · <a href="#playlist">Add your own playlist</a> · <a href="#features">Features</a> · <a href="#metadata">Metadata</a> · <a href="docs/TESTED-DEVICES.md">Tested Devices</a> · <a href="docs/CHANGELOG.md">Changelog</a> · <a href="docs/KNOWN-ISSUES.md">Known Issues</a> · <a href="#roadmap">Roadmap</a> · <a href="#support">Support</a></p>
Ultra Zenith is an independently developed media player designed for comfortable browsing and playback on phones, tablets and televisions, with a Windows desktop edition in development. It brings a consistent interface to different screen sizes while adapting playback and navigation to each platform.

> **Release status:** In active development and device testing. No official public installer is currently available. An installer will be published only after final validation and signing.

<a id="features"></a>

## Highlights

- Browse live television, movies and series from your own supported subscription or playlist.
- Navigate with a television remote or touch controls, with a clear focus indicator.
- Continue watching, manage favorites and explore available categories.
- Personalize the appearance with five visual themes.
- Create and edit up to four personal profiles, with confirmation before deletion.
- Choose available audio and subtitle tracks, and adjust subtitle presentation where supported by the playback platform.
- The updated subtitle selector is compact and aligned to the player controls, with unchanged subtitle styling and available-track selection. The revised two-screen view uses two equal aspect-fit panes in wide layouts, black bars where needed and independent controls, subject to platform and connection limits.
- Configure supported live stream formats such as MPEG-TS and HLS.
- Enrich matching movie and series information using TMDB; unavailable or uncertain data is not invented.
- Transfer supported subscriptions locally via QR between compatible devices connected to the same local network.
- Arabic and English interface support, with responsive layouts for phone, tablet and TV.
- Electronic program guide (EPG) from the provider, with an optional XMLTV URL per subscription where supported.
- In-app help and guidance.

Feature availability varies with device, operating system, media format and source capabilities. Some functions remain under validation and are not a release guarantee.

<a id="local-transfer"></a>

## Local subscription transfer via QR

Subscription transfer takes place only inside the app and over the same local network. Internet-based subscription transfer is not available. This approach protects subscription privacy, avoids reliance on external relay servers and reduces failures caused by external services. QR codes are not intended for entering subscription details on the website.

Choose Send or Receive on compatible devices, review and approve the transfer, and wait for confirmation of successful import. Profile names are preserved where possible; duplicate subscriptions are not added, and a different subscription with a conflicting name is assigned a unique name after review. Sending and receiving depend on platform support; Samsung sending is not currently available. Physical cross-device compatibility remains under validation.

This restriction applies only to transferring subscriptions, not streaming, TMDB or translation services.

<a id="metadata"></a>

## Metadata enrichment

The provider's original catalog and displayed titles are preserved. External metadata is used only to enrich a verified match, rather than replacing the provider's identity or supplying a playlist.

- **TMDB:** shared project metadata is available when supported and configured. An optional personal TMDB API key may be added by users who prefer to use their own key.
- **TheTVDB:** optional additional metadata source using the user's own personal API key, where supported and configured.

Neither personal key is mandatory for using the player. Results depend on matching accuracy, source availability, licensing, configuration and the platform; not every field or device combination is guaranteed. The in-app Data Enrichment section and User Guide provide, or are planned to provide, registration and API-key acquisition instructions according to each platform's availability. Do not share personal API keys in public reports.

## Platforms

| Platform | Status |
|---|---|
| Android / Google TV | Coming soon — device testing; store release planned |
| LG webOS | Coming soon — the release will be available after the embedded subtitle issue is resolved and verified in actual use |
| Samsung Tizen | Coming soon — approximately 85% complete by project-owner estimate; development is temporarily paused |
| iOS | Coming soon — planned, not yet released |
| Windows x64 | Coming soon — desktop edition in development, Microsoft Store release planned |

All platform store releases are planned and subject to completion of development, validation, signing and the applicable store review; no release dates are promised.

### Windows x64 — preliminary validation

The native Windows x64 application has started successfully. Ten of ten preliminary playback checks passed using synthetic local TS, HLS, MP4 and MKV samples with mpv and VLC, including embedded audio and subtitles. These preliminary tests are not proof of provider-stream compatibility or release readiness.

The Windows x64 desktop edition is planned without ads, with a one-day trial and a one-time purchase. Pricing, trial terms, certification and availability remain subject to final approval; it is not currently available for purchase or download.

<a id="download"></a>

## Download — Android trial coming soon

**Download Trial (not available yet)**

A separate Android trial APK is planned, with six hours of trial access measured from the first activation. The download will be enabled only after the protected trial build is signed and its activation, playback and expiry behavior are validated. It is not currently available.

### Android build targets

The inspected Android test APK identifies a minimum SDK of 24 (Android 7.0) and contains the following native architectures. Android 9.0 or newer is recommended for a better experience.

> **Compatibility notice:** Full compatibility with every device and operating system version is not guaranteed, and playback experience may vary depending on device specifications and supported codecs.

This is a package-level check, not evidence of playback on every device. The public signed trial has not been released, and separate architecture-specific downloads are not promised.

| Architecture | Package evidence | Public trial download |
|---|---|---|
| arm64-v8a (64-bit ARM) | Included in inspected test APK | Coming soon |
| armeabi-v7a (32-bit ARM) | Included in inspected test APK | Coming soon |
| x86_64 (64-bit x86) | Included in inspected test APK | Coming soon |

<a id="playlist"></a>

## Add your own playlist

After the official release:

1. Obtain the signed installation package from the verified official project website or store when available.
2. Install it following your device's instructions. If Android asks for permission to install the official file, allow installation from that trusted source only when you intend to install it; restore that permission afterward if not needed.
3. Open Ultra Zenith, create or select a profile, then choose Add subscription.
4. Select M3U/M3U+ and enter the playlist link supplied by your licensed provider, or choose Xtream Codes and enter the provider's server address, username and password.
5. Confirm the details and wait for the available catalog to load. Supported categories and content depend on the source.

Use HTTPS where your provider supports it; plain HTTP can transmit account information without transport encryption. Do not post subscription links or credentials in public issues. The player does not supply playlists, channels or media.

## Screenshots and walkthrough

Approved screenshots are available on the official project website. They use fictional demonstration content, not private subscriptions or accounts.

**Website previews — original application UI rendered from source in a fictional test environment, not evidence of physical-device operation.** Existing gallery images may show an earlier interface revision; Windows screenshots will be added only after approval.

<p align="center"><img src="assets/site-preview-en.png" width="720" alt="Source-rendered desktop website preview with fictional data"><br>Desktop website preview</p>
<p align="center"><img src="assets/site-preview-mobile-en.png" width="260" alt="Source-rendered mobile website preview with fictional data"><br>Mobile website preview</p>

[Explore the official website and screenshot gallery](https://uzzenith-dev.github.io/ultra-zenith-player/).

## Testing and release notes

- [Tested devices and QA](docs/TESTED-DEVICES.md)
- [Changelog](docs/CHANGELOG.md)
- [Known issues](docs/KNOWN-ISSUES.md)
- [Fixes and investigation record](docs/FIXES.md)
- [Security and privacy](docs/SECURITY.md)

Testing is reported by actual scenario, not as a promise of universal compatibility. Successful source-level or synthetic tests are distinguished from real playback tests.

## Availability and pricing

The planned mobile and TV editions are intended to be free; nonintrusive advertising may be considered in the future, subject to separate review. A separate ad-free Windows edition is planned as described above. Planned release protections include signed builds, code obfuscation where supported, encryption of sensitive application data, and secure trial activation. These controls remain subject to implementation and verification; no client application can be guaranteed tamper-proof. The app does not include channels, subscriptions, movies, series, or a streaming service. Users must provide their own lawful media sources and comply with the relevant terms and rights.

## Development

**About the project owner**

I am passionate about learning and technology, and I am not a professional developer or programmer. I learned from an up-and-coming programmer, Faisal Khaled.

The project is developed under its owner's supervision and review. AI tools were used as an additional reference when researching solutions to some technical issues. This repository is dedicated to introducing the project, documenting it and announcing its releases; it contains no application source code.

<a id="website"></a>

## Official website

Official project website: [Ultra Zenith Player](https://uzzenith-dev.github.io/ultra-zenith-player/)

<a id="roadmap"></a>

## Roadmap

- Complete Android playback and interface validation; resume LG and Samsung validation later.
- Prepare the signed and protected six-hour Android trial, including secure first activation and expiration tests.
- Prepare store submissions for Android / Google TV, LG webOS and Samsung Tizen, subject to their respective review processes.
- Develop and validate iOS support, then prepare its store submission.
- Complete Windows x64 UI and playback validation, prepare the Microsoft Store submission, and verify the planned trial and purchase flow before release.
- Publish approved screenshots, release notes and official download links only as each milestone is ready.

<a id="support"></a>

## Support and feedback

Read the [known issues](docs/KNOWN-ISSUES.md) and [tested-device report](docs/TESTED-DEVICES.md) first. [Report a problem](https://github.com/uzzenith-dev/ultra-zenith-player/issues/new/choose) using the Arabic or English issue form. Sign in to GitHub, provide your platform, device model, app version and reproducible steps, then submit. The report is public. Do not share subscription details or credentials. For sensitive concerns, see [security guidance](docs/SECURITY.md).

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB. Third-party components and their applicable notices will be listed with the released application.





























