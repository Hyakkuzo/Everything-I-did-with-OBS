# OBS production audit · 17 December 2026

**Public edition** · [Inventory](inventory.json) · [Checksums](SHA256SUMS.txt)

This audit covers a three-camera basketball production with instant replay, a score overlay and an operator-approved LED output. The desktop audit was read-only. OBS was running, and its saved collection changed during the inspection. Findings describe the captured state on this date.

**[CONFIRMED] The saved wall path was incomplete.** OBS recorded deletion of the Replay scene and renaming of both side scenes. The later collection retained a replay media source but no Replay scene or saved projector. Windows reported one active display. The scripts still looked up the former camera scene names.

**Evidence labels** apply to each section and its table rows unless another label appears. [CONFIRMED] denotes saved data, observed runtime evidence or behavior read from source. [RUNTIME-ONLY] requires a live check. [UNKNOWN] denotes an unresolved cause, missing target or unverified association.

## [CONFIRMED] Intended signal flow

~~~text
Main capture and two phone cameras
                |
        production scenes <--- shared logos and browser scoreboard
                |
             Program ---------> stream and recording (shared video encoder)
                |-----------> native replay history
                |-----------> Program Feed below replay media on the wall scene

Clean switched camera and up to three camera histories
                |
                +----> saved angles ---+
Native history -----> saved broadcast -+--> Replay Control <--- dropped archive
                                               |
                                     prepare / inspect / approve
                                               |
                                         replay media
                                               |
                                      scene projector --> LED feed
~~~

The diagram describes the intended design. The missing scene interrupts the wall path. The browser scoreboard, native OBS hotkeys and the projected replay each have separate controls.

## [CONFIRMED] Findings by operational priority

|Priority|Evidence|Production impact|
|---|---|---|
|1|Replay was removed while the audit was running. The wall guard requires exactly two independent displays and a valid visible media item.|A controller can appear ready for private review while the wall send remains blocked.|
|1|The scenes changed from **sidecam1 / sidecam2** to **Left Cam / Right Cam**. The scripts retain the original names.|Name-based discovery misses the renamed scenes. The later buffer start logged the main camera and clean feed only.|
|1|DirectShow reported device lookup and configuration failures on startup. An earlier session negotiated 1080p60 MJPEG.|A successful buffer start alone cannot confirm that a camera supplied pictures.|
|1|A short recording reported nine frames lost to rendering lag (3.5%). Native replay reported nine (2.6%), one camera four (1.4%) and clean replay nine (2.7%).|Outputs overlap. Adding these counts can double-count a single stall.|
|1|Two encoder stop summaries reported 9/453 (2.0%) and 4/329 (1.2%) skipped frames.|An encoder stop counter does not identify the affected output when the log leaves that association out.|
|1|A prior long stream lost 38,951 frames (3.9%) to bandwidth or connection stalls. Other summaries showed nonzero counts rounded to 0.0%.|Inspect the underlying counts and separate network loss from rendering and encoding lag.|
|1|The same long session logged 205,458 Mic/Aux restart messages. The oldest retained log had 172,342 audio restarts.|A source excluded from the stream track can still run and log audio stalls. Counts are log messages, not independent failures.|
|2|The wall mirror installer latches success. Setup can create a missing scene at initialization or certain frontend events.|Deleting the scene later can leave an incomplete mirror. Verify the layering and the exact media item name after recovery.|
|2|The alternate camera collection retains different microphone shortcuts. The reconnect helper and the available camera source use different names in different collections.|Changing collections can change key behavior and leave reconnect logic without a matching target.|

**[UNKNOWN]** The evidence does not isolate one cause for the frame losses, audio restarts or a prior access violation during deferred scene cleanup. The crash stack passes through source and scene-item release. It does not identify a responsible script or plugin.

## [CONFIRMED] Broadcast configuration

|Setting|Captured value|
|---|---|
|OBS / operating system|OBS Studio 33.0.1 on 64-bit Windows 11|
|Canvas and output|1920 × 1080, common FPS selector 60, video initialization 60/1|
|Color|NV12, Rec. 709, partial range|
|Video encoder|NVENC H.264, CBR 6,000 kb/s, keyframe interval 2 s, P2, HQ, two B-frames|
|Optional processing|Multipass, lookahead and adaptive quantization disabled|
|Recording|Standard hybrid MP4, shared stream encoder, track 1|
|Native replay|63 s, 512 MB|
|Audio|48 kHz stereo. Desktop Audio was the only unmuted source routed to track 1 in the primary collection.|
|Mic/Aux|Unmuted, mask 254, offset −354 ms. Three-band equalizer, gain and limiter.|
|Replay audio|Wall media muted. Prepared cuts omit audio.|
|System evidence|NVMe storage, hardware GPU scheduling enabled, OBS priority High. A GPU priority setup warning also appeared.|

A retained recording profile used software x264 and 30 seconds of history. The later profile uses NVENC and 63 seconds. The inactive integer and fraction FPS settings still contain 30. The selected common FPS mode and startup log both indicate 60.

The power sample reported a 28.74 W current limit, 60 W default and zero encoding sessions. It was taken separately from the later recording. It cannot establish GPU load during that recording.

### [CONFIRMED] Camera and operator controls

|Control|Saved action in the primary collection|
|---|---|
|Numpad 4 / 5 / 6|Left / main / right camera|
|Numpad 7 / 8|Show / hide Scoreboard on the three camera scenes|
|Numpad 9|Cover scene|
|Ctrl+Shift+R|Preview request. A second saved profile action uses the same shortcut.|
|Ctrl+Shift+Enter|Request an approved replay on the walls|
|Space, left and right arrows|Play/pause, move five seconds. Shift with arrows moves one second.|

The shared scoreboard was locked at (142, 875) on all three scenes. Its scale was approximately (1.9247, 1.9627). Both native slide transitions were 350 ms, using left for show and right for hide. The scoreboard and logo groups were saved hidden. The scene-item IDs were 7, 7 and 3 for main, left and right.

The main input requested 1920 × 1080 with a frame interval of 166666 in DirectShow units. Historical logs include both MJPEG and YUY2 at 60 fps. Phone logs include HEVC at 1080p60 as well as an earlier 120 fps configuration. These records describe different sessions.

## [CONFIRMED] Replay design and timing

### Capture and resource limits

The native history shares the main video encoder. The clean capture module creates one switched clean view. The camera module scans visible items recursively, skips disabled sources and deduplicates network devices by normalized host. It prefers an existing running buffer, then an active source, with a stable tie-break. USB sources use source identity. Retiring encoders continue to consume slots until they stop.

Camera startup is staggered at one per second with at most three slots. Each auxiliary replay output requests 63 seconds and 128 MB. The clean encoder requests 5,500 kb/s and camera encoders 5,000 kb/s. Both request H.264 CBR, P1, ultra-low latency, a one-second key interval, zero B-frames and no lookahead or psycho-visual tuning. The intended steady-state video budget is one main, one clean and up to three cameras. Temporary processing and other applications can add load.

The power guard samples the enforced limit at most once per second. A valid reading at or below 10 W pauses the auxiliary feeds. A higher reading releases the guard. If initialization fails, full capture can remain possible. Failed reads after a successful sample retain the prior state. This guard does not measure frame time.

The clean view copies a camera transform and crop. A fallback scene can include graphics. Clean saves expire after 12 seconds and individual camera saves after 15. The camera status can show 60 seconds before its 63-second ready threshold.

### Private review and preparation

A new native save supersedes an archive drop. The operator can select the last 30, 45 or 60 seconds of available footage. The controller accepts MP4, MKV, MOV, TS and AVI. It identifies a clean companion using the nearest timestamp within four seconds and can use last-write time when filename data is missing.

The Hidden control chooses a matching clean recording when available. For a standalone clip it can instead conceal the logo and score regions, scaled from a 1920 × 1080 reference. The rectangles extend from (725, 0) to (1200, 150) and (135, 870) to (1185, 1065). Filtering estimates the covered image and can damage an unrelated layout. Input, treatment and selected duration distinguish cached cuts.

The controller reads movie and video-track timing from MP4 headers. Other archive probes prefer positive video duration, then container duration. The trim start is the larger of zero and captured duration minus selected seconds. After processing, accepted duration must be positive, within 0.04 seconds above the requested length and no more than 0.35 seconds short of the available selection.

The capability scan builds a sequence of CUDA decode with NVENC, CPU decode with NVENC and CPU x264. Copy is available only if the scan found no encoder and no filter is required. **When the native buffer is reported active or a save is in progress, both NVENC trim modes are skipped.** The software cut uses three encode threads, ultrafast and CRF 19. Re-encoded cuts request a six-frame GOP, no B-frames, no edit list and fast-start metadata. Encoding timeouts are 65 seconds, or six seconds for copy. The child requests below-normal priority.

Two metadata samples had video durations of 61.183333 and 62.700000 seconds. Both reported 60/1 average fps. A configured upper limit does not guarantee the exact duration of every saved clip.

### Seek, link and wall protection

|Mechanism|Behavior|
|---|---|
|Preview slider|User movement seeks immediately. Programmatic updates are guarded. A hold of 90 ms can pause dragging and resume can be deferred 80 ms.|
|Decoder settling|Local polling avoids overwriting the position for 500 ms. Keyboard steps clamp to 50 ms before the end.|
|Wall sync|Absolute position requests use milliseconds. The controller waits up to 1,200 ms for movement, 700 ms for rate and 340 ms for other changes. A target within 500 ms can acknowledge a seek. Drift above 0.38 seconds can trigger correction.|
|Media transport|The wall helper holds the requested position for 250 ms after asynchronous movement and emits an immediate status update. The queue holds up to 12 requests.|
|Zoom|Multiplicative 1.16 steps, constrained to 1×–4×. The normalized span is 100,000 divided by magnification. Pan is constrained to frame bounds.|
|Polling|The UI dispatches every 100 ms and checks for fresh bridge data at intervals of at least 150 ms. State expires after four seconds, camera data after five and wall data after two.|
|Approval|The controller and bridge compare the selected clip, prepared cut, requested length and approval state. A fresh selection, an unavailable file, an unsafe display or a minimized controller can prevent sending.|

The IPC uses small state and command files. Writers use temporary files and replacement for several channels. A separate approval marker and an occupied command slot create possible failure windows. The marker, queue and media open are separate operations. A wall status acknowledgment cannot confirm the picture on a physical panel.

## [CONFIRMED] Snapshot and loaded add-ons

The local audit catalogued 52,533 paths, including 1,619 custom-scope entries across production assets, settings, bundled files and saved revisions. It indexed 594 implementation paths representing 349 distinct texts and recorded 27,582 original text checksums. The inventory summarizes all ten retained OBS logs.

|Loaded add-on|Observed version|
|---|---|
|Move Transition|3.2.1|
|Fly Scoreboard|5.1.0|
|Aitum Multistream|1.0.9|
|Replay Source|1.8.2|
|DroidCam|2.5.1 (installed product)|
|LensLink|1.17.1-beta.4|
|Sports Replay|1.3.0|

|Custom component|Role|Lines in local source|
|---|---|---:|
|camera-replays.lua|Visible camera buffers and wall transport|475|
|court.lua|Clean switched capture and scoreboard visibility|275|
|dji-reconnect.lua|Camera receiver recovery|74|
|replay-power.lua|Auxiliary capture power guard|54|
|replay-second-display.lua|Replay buffer, approval and projector bridge|427|
|replay-zoom.lua|Linked wall crop|104|
|ReplayControl.cs|WPF operator logic|1319|
|ReplayControl.xaml|WPF interface layout|180|
|ReplayControl.exe|Desktop replay controller|—|

## [CONFIRMED] Other components

- Fly Scoreboard uses a dedicated local WebSocket with a one-second reconnect and file-poll fallback. State versioning protects against an older poll overwriting newer socket data. The display uses elapsed wall time for the clock. A fifth foul displays P, period values are bounded to 1–5 and the fifth period displays OT. A period advance within a template can reset both teams’ fouls. The dock data and basketball template have different saved key maps.
- Animated Lower Thirds has a control panel, browser source, local preference storage and separate browser channels for controls, feedback and fonts. A separate scorebug project includes manual overrides and an OCR polling path.
- The camera receiver uses MediaMTX and a local RTSP reader. Reconnect logic inspects the last 16 KiB of a log, tracks publisher changes and retries up to three times at four-second intervals.
- Sports Replay has a separate capture filter, compressed packet storage, keyframe-aware eviction, playback source and dock. Its presence does not establish use by the custom controller.
- Looking Glass multiview project files were present. The audit did not identify a loaded module for that project. Concat had a 24 fps editing project. The OBS profile used 60 fps independently.

## [RUNTIME-ONLY] Private verification checklist

1. Verify both independent desktops and the intended wall display with the audience output isolated.
2. Confirm the camera scene names used by both scripts. Check the actual pictures and each available angle after a full minute of capture.
3. Inspect the wall scene and layer order. Confirm that returning to live follows the current Program camera while sending a replay leaves Program unchanged.
4. Test private review with a live save and a dropped archive. Check the clean companion, all durations, single-click seeks, dragging, zoom and transport during wall playback.
5. Check scoreboard transitions across cameras, actual shortcut delivery and track 1 audio. Monitor the audio restart count.
6. During a controlled simultaneous output test, collect raw rendering, encoding and network counters separately. Compare idle, startup, steady state and replay-save intervals.

## Publication scope

This edition retains the operating design, findings, component statistics and timing rules. It omits private paths, personal filenames, network addresses, device and session identifiers, account details, exact system inventories, raw settings, logs, source listings and the original machine checksum manifest. Counts describe the original audit scope. They do not represent individual files uploaded here.

The public checksum file covers the report and inventory in this directory. Verify them from that directory with `sha256sum -c SHA256SUMS.txt`. The original files remain local.
