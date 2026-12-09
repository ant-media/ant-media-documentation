---
title: Overview, Features & Requirements
description: See how the SCTE-35 plugin turns cue messages in an SRT feed into HLS markers for server-side ad insertion.
keywords: [SCTE-35, SRT, HLS ad markers, SSAI, Ant Media Server]
sidebar_position: 1
---

# Overview, Features & Requirements

SCTE-35 messages tell downstream systems when an ad break starts and ends. In Ant Media Server (AMS), the SCTE-35 plugin reads those messages from the MPEG-TS payload of an incoming SRT stream. It adds break markers to the HLS media playlist that AMS returns over HTTP.

The encoder or playout system supplies the cues. AMS serves the marked HLS stream. A server-side ad insertion (SSAI) service such as AWS Elemental MediaTailor requests ads from an ad decision server and stitches them into the viewer's playback session.

```text
Encoder with SCTE-35 cues → SRT / MPEG-TS → AMS → marked HLS → SSAI service → HLS player
```

## Features

| Feature | What to expect |
| --- | --- |
| Cue detection | The plugin reads SCTE-35 sections with table ID `0xFC` and uses `splice_insert` messages to open and close ad breaks. |
| Live HLS markers | The manifest filter adds `#EXT-X-CUE-OUT`, `#EXT-X-CUE-OUT-CONT`, and `#EXT-X-CUE-IN` to applicable media playlists as AMS serves them. |
| Adaptive bitrate (ABR) | Plugin 1.1.0 aligns cue placement across renditions using program date-time and segment boundaries. |
| Break duration | With plugin 1.1.0, a break with a signaled duration can close at that duration when the sender omits cue-in. |

See the [plugin source and changelog](https://github.com/ant-media/Plugins/tree/master/SCTE35Plugin) for implementation and version details.

Use `splice_insert` for this workflow. The current packet listener parses `time_signal`, but only forwards cue-out and cue-in events to the HLS break tracker. [Packet listener implementation](https://github.com/ant-media/Plugins/blob/master/SCTE35Plugin/src/main/java/io/antmedia/scte35/SCTE35PacketListener.java)

## Requirements

- **Ant Media Server Enterprise Edition** and a plugin JAR built for your AMS release. The SCTE-35 integration was introduced in AMS 2.17.0. Use a compatible plugin build for your installed release. [AMS 2.17.0 release notes](https://github.com/ant-media/Ant-Media-Server/releases/tag/ams-v2.17.0)
- **An SRT sender with SCTE-35 output** in its MPEG-TS payload. The sender must be able to reach the AMS SRT ingest port, UDP `4200` by default. [SRT ingest](../publish-live-stream/srt/srt.md)
- **HLS muxing enabled** in the receiving application. Keep `program_date_time` in the application's HLS flags so the filter can place a break on the HLS timeline across renditions. [HLS playback](../playing-live-stream/hls-playing.md)
- **A downstream ad insertion service, ad decision server, and HLS player** to test ad replacement. You can validate the AMS cue markers using the origin playlist first. [Testing with MediaTailor](./aws-elemental-mediatailor.md)

Continue with [Installation & Usage](./installing-the-scte35-plugin.md).
