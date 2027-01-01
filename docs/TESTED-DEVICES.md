# Tested devices and QA

[العربية](TESTED-DEVICES.ar.md) · [Project overview](../README.md)

This report summarizes observed test evidence during development. It is not a certification of every channel, source or hardware combination. Test identifiers are anonymized; private accounts, credentials, provider endpoints, device identifiers and logs are intentionally omitted.

| Platform / scenario | Observed result | Interpretation |
|---|---|---|
| Android R4G, 48 timed MPEG-TS checks | 42 with no post-output buffering; 6 temporary buffering cases recovered | An additional startup failure was observed separately |
| Android R4G, rapid navigation | 32 rapid MPEG-TS switches; all 32 produced verified output | Separate stress scenario |
| Android R4G, representative HLS | 3 actual successes, then HTTP 403 on returning to a channel | Prior generation was verified closed; no retry. Root cause remains unresolved. |
| Android R4G, independent VLC manual MPEG-TS | One actual 61-second playback and four rapid switches with verified audio/video | Sample only; no universal compatibility claim |
| Android VOD | 20 titles (5 films and 5 series on each of two anonymized subscriptions) all produced verified output | Embedded text was present in all 10 sampled on one subscription and none of the other 10; broader compatibility remains under validation |
| LG webOS, MPEG-TS | 13 sustained for one minute; 11 verified failures | Root cause remains under investigation |
| LG webOS, HLS channel return | Failure observed on return to a channel | Under investigation |
| LG webOS, embedded text subtitles | Native playback and audio were observed; embedded text compatibility remains unresolved | Further device validation required |

Samsung Tizen and iOS are not presented as completed device-tested releases. More devices and media formats will be added as their validation is completed.

## Test policy

- Report exact scenario and pass/recovery/failure separately.
- Use synthetic fixtures for reproducible source-level checks.
- Never bypass source authentication, access restrictions or subscription connection limits.
- A passed test is limited to its observed device, build, source and scenario.




