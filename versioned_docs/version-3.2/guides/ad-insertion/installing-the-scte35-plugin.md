---
title: Installation & Usage
description: Install the SCTE-35 plugin, publish an SRT feed with cues, and validate markers in the HLS media playlist.
keywords: [SCTE-35 plugin, installation, SRT ingest, HLS, Ant Media Server]
sidebar_position: 2
---

SCTE-35 is an industry standard used in live broadcasting to signal when an advertisement break should start and end.

For example, during a live sports broadcast, a broadcaster can send SCTE-35 markers to indicate a 30-second commercial break. Ant Media Server detects these markers from the incoming SRT stream and adds the corresponding ad markers to the HLS playlist.

A downstream ad insertion service, such as AWS Elemental MediaTailor, uses these markers to replace the original content with advertisements and resume the live broadcast once the break ends.

Ant Media Server handles the detection and signaling of ad breaks, while the actual ad insertion is performed by the downstream service.

# Installation & Usage

Follow these steps on the AMS instance that receives the SRT stream and serves the HLS origin. The commands use the default install directory, `/usr/local/antmedia`, and the example application `LiveApp`. Substitute your own installation path and application name where they differ.

For a cluster test, direct MediaTailor's origin requests to the node receiving the SRT feed. The plugin tracks cues in memory on that node. [Plugin implementation](https://github.com/ant-media/Plugins/blob/master/SCTE35Plugin/src/main/java/io/antmedia/plugin/SCTE35Plugin.java)

## 1. Obtain and deploy the plugin JAR

Use a compiled JAR compatible with your AMS release. You can contact [Ant Media Support](mailto:support@antmedia.io) for the matching build or build from the matching source revision.

To build from source, check out a revision compatible with your server, then run `bash build.sh` from the `SCTE35Plugin` directory with a JDK and Maven installed. This produces `target/ant-media-scte35-plugin.jar`. The current `master` POM targets Java 17 and references AMS `4.0.0-SNAPSHOT`. For a released AMS version, confirm compatibility before choosing a source revision. [Build script](https://github.com/ant-media/Plugins/blob/master/SCTE35Plugin/build.sh) · [Maven configuration](https://github.com/ant-media/Plugins/blob/master/SCTE35Plugin/pom.xml)

From the directory containing the JAR, copy it into the plugins directory. Adjust the source filename if your build uses a different name. When upgrading, move the previous SCTE-35 JAR out of the plugins directory so AMS loads one copy.

```bash
sudo install -o antmedia -g antmedia -m 0644 ant-media-scte35-plugin.jar /usr/local/antmedia/plugins/
```

## 2. Register the manifest filter

Back up `/usr/local/antmedia/webapps/LiveApp/WEB-INF/web.xml`. For each application that will serve marked HLS, add this filter definition and the mapping inside `<web-app>`. Place the new mapping after the `HlsManifestModifierFilter` mapping so the filters run in the correct order.

```xml
<filter>
    <filter-name>SCTE35ManifestModifierFilter</filter-name>
    <filter-class>io.antmedia.scte35.SCTE35ManifestModifierFilter</filter-class>
    <async-supported>true</async-supported>
</filter>
<filter-mapping>
    <filter-name>SCTE35ManifestModifierFilter</filter-name>
    <url-pattern>/streams/*</url-pattern>
</filter-mapping>
```

Enable HLS muxing in the application. In **Settings → Advanced**, keep `program_date_time` in `hlsflags`. It is enabled by default. If you have overridden the flags, add it back while retaining the other flags you use. This example shows how `red5-web.properties` specifies both flags.

```properties
settings.hlsflags=delete_segments+program_date_time
```

## 3. Restart AMS and check the log

```bash
sudo systemctl restart antmedia
sudo tail -f /usr/local/antmedia/log/ant-media-server.log
```

Look for a message that the SCTE-35 plugin initialized and that `SCTE35ManifestModifierFilter` is registered. If the registration check reports an error, check the filter and mapping in the receiving application's `web.xml`. If the plugin fails to load, check the JAR permissions and its compatibility with your AMS release.

## 4. Publish a cue-bearing SRT stream

Use an encoder or relay that preserves SCTE-35 sections in the MPEG-TS payload. Configure `splice_insert` with `out_of_network_indicator=1` and a positive break duration for cue-out. When content resumes, send `splice_insert` with `out_of_network_indicator=0` and the same splice event ID for cue-in. Verify cue preservation after any remux or transcode. An SRT connection can carry audio and video successfully even when an intermediate tool drops the cue data.

To run a file-based test, install `pv` and `srt-live-transmit` on the sender and download the [plugin's MPEG-TS test file](https://drive.google.com/file/d/1fVERcuoeaZSz4VMJEZBjpiRN0_F8Ytpm/view). Replace `ams.example.com` with your ingest hostname and use the application and stream ID you want to test.

```bash
pv -L 19K scte35_spliceInsert_2hour_demo.ts |
  srt-live-transmit file://con "srt://ams.example.com:4200?streamid=LiveApp/scte-test"
```

`pv -L` limits the send rate in bytes per second. `19K` is the example pacing for this fixture. For another file, start with its transport-stream bitrate divided by eight. Use the publishing token or, where supported, the SRT passphrase required by your application. [SRT ingest and authentication](../publish-live-stream/srt/srt.md)

## 5. Confirm the cue markers at the AMS origin

Fetch a **media playlist** over HTTP while the stream is live. The servlet filter adds the tags to the GET response, so reading the playlist file from disk will miss them. For ABR, open the multivariant playlist at `scte-test_adaptive.m3u8`, then use a media playlist URI listed there.

```bash
curl -fsS 'https://ams.example.com:5443/LiveApp/streams/scte-test.m3u8' |
  grep -E '^#EXT-X-(PROGRAM-DATE-TIME|CUE-OUT|CUE-IN)'
```

Adjust the origin URL for your installation. Start fetching before the cue, then repeat across the break. Live playlists slide forward and older markers roll out of view. Use these markers to verify the break.

| Marker | What to verify |
| --- | --- |
| `#EXT-X-PROGRAM-DATE-TIME` | Segment timestamps are present and advancing. |
| `#EXT-X-CUE-OUT:30.000` | The break starts. The value is the signaled duration in seconds, 30 in this example. |
| `#EXT-X-CUE-OUT-CONT` | The break continues on subsequent segments. |
| `#EXT-X-CUE-IN` | The break ends and program content resumes. |

With ABR, compare the program date-time at the break across rendition playlists. The segment sequence numbers can differ. If AMS logs cue detection but the GET responses are unmarked, check program date-time, the application filter mapping, and whether a proxy or CDN is caching or serving a static copy of the media playlist.

When the origin shows the markers, continue with [Testing with MediaTailor](./aws-elemental-mediatailor.md).
