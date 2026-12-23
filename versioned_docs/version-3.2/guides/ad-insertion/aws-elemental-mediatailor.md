---
title: AWS Media Tailor Integration
description: Connect a cue-marked Ant Media Server HLS origin to AWS Elemental MediaTailor and verify a live ad break.
keywords: [AWS Elemental MediaTailor, SCTE-35, SSAI, VAST, HLS, Ant Media Server]
sidebar_position: 3
---

# Testing with MediaTailor

This test uses AWS Elemental MediaTailor for server-side ad insertion (SSAI). Keep the SRT publisher running and verify the cue markers at the AMS origin before configuring AWS. [Validate the AMS origin playlist](./installing-the-scte35-plugin.md#5-confirm-the-cue-markers-at-the-ams-origin)

## 1. Prepare the origin and a test ad

- **HLS origin**. Use an endpoint MediaTailor can reach on HTTP port `80` or HTTPS port `443` with a publicly trusted certificate. AMS's usual `5080` and `5443` ports are useful for direct checks. For MediaTailor, serve HLS through a reverse proxy or load balancer on a supported port and forward requests under the application's `/streams/` path to AMS. From outside your network, confirm that you can fetch the multivariant playlist, the referenced media playlists, and their segments. [AWS origin requirements](https://docs.aws.amazon.com/mediatailor/latest/ug/getting-started-ad-insertion.html)
- **Manifest format**. Use a live HLS multivariant playlist such as `scte-test_adaptive.m3u8`. Check that its `#EXT-X-STREAM-INF` entries include `BANDWIDTH`, `RESOLUTION`, and `CODECS`. Check that the media playlists declare HLS version 3 or higher and carry the cue tags. If your stream has no ABR settings, verify that your plugin build generates a usable multivariant playlist, or configure an HLS rendition. [AWS HLS manifest examples](https://docs.aws.amazon.com/mediatailor/latest/ug/manifest-hls-example.html)
- **Ad decision server (ADS)**. For a repeatable test, host a static VAST response that returns a reachable MP4 with both audio and video. Set the VAST duration to match the asset and choose an ad that fits your test break. For example, use a 30-second ad with a 30-second cue-out. Confirm that AWS can reach the VAST URL and the media URL it references. [AWS static VAST example](https://aws.amazon.com/blogs/media/build-your-own-vast-3-0-response-xml-to-test-with-aws-elemental-mediatailor/)
- **AWS permissions**. Use an AWS account with permission to create a MediaTailor playback configuration. Enable MediaTailor logging to CloudWatch if you need session diagnostics. [AWS setup and testing steps](https://docs.aws.amazon.com/mediatailor/latest/ug/getting-started-ad-insertion.html)

## 2. Create a playback configuration

In the MediaTailor console, choose **Create configuration** and enter a name such as `ams-scte-test`. Use the default server-side ad insertion workflow for this test.

| Setting | Example |
| --- | --- |
| **Video content source** | `https://origin.example.com/LiveApp/` |
| **Ad decision server** | `https://ads.example.com/test-ad.vast.xml` |

For this example, the origin multivariant playlist is `https://origin.example.com/LiveApp/streams/scte-test_adaptive.m3u8`. The path relative to the configured content source is `streams/scte-test_adaptive.m3u8`. Keep that relative path when constructing the playback URL. [AWS playback configuration settings](https://docs.aws.amazon.com/mediatailor/latest/ug/configurations-create.html)

## 3. Play the personalized HLS stream

1. Copy the full **HLS playback prefix** from the configuration. It includes the HTTPS scheme and the `/v1/master/` path.
2. Append the relative manifest path. Use the complete URL in an HLS player.

   ```text
   https://MEDIA_TAILOR_HOST/v1/master/ACCOUNT_HASH/ams-scte-test/streams/scte-test_adaptive.m3u8
   ```

3. Start playback before the cue-out, then trigger a known break or wait for the fixture's next cue. Confirm that the ad plays and that the program resumes at the end of the break. If the first break passes without an ad while MediaTailor prepares the creative, retry on a subsequent break.
4. Keep the direct origin playlist open as a comparison. The origin media playlist shows the cue; the personalized media playlist shows the replacement segments when the ad is filled. Use the player's network inspector to follow the child playlist from the multivariant URL.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| MediaTailor cannot load the origin | Fetch the configured prefix plus the relative manifest path from outside your network. Check DNS, TLS, standard ports, route forwarding, and whether the child playlists and segments are reachable. |
| The AMS origin plays but shows no break markers | Inspect a current media playlist directly from AMS. Check that the sender preserves SCTE-35, the filter is registered, and `#EXT-X-PROGRAM-DATE-TIME` is present. Avoid cached live manifests while testing. |
| The marked origin plays through without an ad | Verify that playback uses the MediaTailor URL and starts ahead of the break. Check CloudWatch for the origin response, ad request and response, and creative errors. A VAST response can be empty, point to an inaccessible MP4, or return an ad that does not fit the break. |
| The ad appears in the manifest but playback stalls | Check the player's network requests for failed content or ad segments. For browser players on a different domain, check CORS on the responses the player fetches. |

For a server-side reporting test session, append `?aws.logMode=DEBUG` to the MediaTailor playback URL after granting CloudWatch logging permissions. Use the session ID to correlate the origin response with the generated manifest. [AWS debug logging](https://docs.aws.amazon.com/mediatailor/latest/ug/debug-log-mode.html)

When the test is complete, remove the test playback configuration and any temporary assets you no longer need. [AWS cleanup steps](https://docs.aws.amazon.com/mediatailor/latest/ug/getting-started-ad-insertion.html)
