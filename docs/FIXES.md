# Fixes and investigation record

[العربية](FIXES.ar.md) · [Overview](../README.md) · [QA](TESTED-DEVICES.md)

This public record distinguishes observed behavior, investigated causes, proposed or applied approaches, and verified results. It deliberately omits private accounts, operational details, raw logs and source code.

| Problem | Finding and approach | Evidence and current state |
|---|---|---|
| Android startup and navigation | Investigated startup and page work; performance improvements were tested in controlled scenarios. | An earlier Android build measured 3.71 s versus 16.7 s in a controlled startup comparison. Limited to that test; current release-wide performance remains under validation. |
| Android MPEG-TS switching | Tested timed switching and rapid navigation; temporary buffering was observed and recovered. | 48 timed checks: 42 with no post-output buffering, 6 recovered; 32 rapid TS switches: 32 verified outputs. One additional startup failure, separate. Verified sample only. |
| HLS returning to a channel | Return failure varies by source/platform and remains under investigation. Root cause is not established across all sources. | Android: three representative HLS successes, then HTTP 403 on channel return despite verified previous-generation closure; no retry. Independent VLC manual TS: 61 seconds and four rapid switches with actual audio/video. LG HLS return failure observed. Open. |
| LG MPEG-TS playback | Tested distinct manual channel playback; success and failure both recorded. Root cause of failed sample remains unknown. | 24 checks: 13 sustained for one minute, 11 verified failures. Open compatibility investigation. |
| Android films and series | Checked actual output and available embedded-track information across two anonymized subscriptions. | 20 titles produced verified output; 10 sampled titles on one subscription had embedded text, 10 on another did not. Does not establish universal subtitle compatibility. |
| Android series menu overlap | Episode chooser can remain behind audio/subtitle menus. A potential correction was tested locally. | Source/local-only validation; physical confirmation still required. Open. |
| LG embedded text subtitles | Native playback and embedded audio observed; embedded text tracks were unavailable in the tested native path. | Source experiments remain separate from production. Embedded-text compatibility unverified. Open. |
| Metadata completeness | Prefer verified metadata matches and language fallbacks rather than uncertain data. | Ongoing improvements and validation; missing or mismatched data may remain. Open. |
| Samsung Tizen | Platform development is temporarily paused; future store release remains planned. | Owner estimate around 85%; no claim of completed physical or production validation. Temporarily paused. |

## Status terminology

- **Verified sample:** direct observed result for the stated scenario only.
- **Source/local-only:** code or synthetic checks, not device proof.
- **Open:** unresolved or not yet physically confirmed.
- **In development:** not an available official release.

The changelog records development milestones separately. These are not Git commits or fabricated release dates.


