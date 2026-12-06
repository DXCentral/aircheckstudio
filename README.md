# Aircheck Studio for SDR#

Preview 0.1.0.0 for SDR# 1922 Beta, Windows x64 / .NET 10.

Record processed station audio, save a tagged MP3 named for the **reception time**, and browse a searchable aircheck catalog. During IQ playback the timestamp comes from the recording and playback position, not the date the MP3 was exported. Live Rewind supplies delayed reception time when available. Ordinary live reception uses the PC's live UTC clock.

## Install

1. Finish active recordings and close SDR# when convenient.
2. Extract the preview ZIP into the directory containing SDRSharp.exe, preserving its Plugins folder.
3. Keep `SDRSharp.Aircheck.dll`, `NAudio.Core.dll`, `NAudio.Wasapi.dll` and `NAudio.WinMM.dll` together in `Plugins\SDRSharp.Aircheck`. The NAudio DLLs are required; they are not other SDR# plugins. Keep older plugin backups outside SDR#'s scan locations.
4. Open **Menu > Plugins > Audio : Aircheck Studio**.

The compact panel has Record, Stop, status/version and Show/Hide for the full catalog. Uncheck **Use compact Show/Hide panel** in the full interface to dock that interface directly instead. No existing Clock, IQ Review, Scheduler, AAP or Live Rewind update is required by this package. Live Rewind is optional.

## Record and save

- Play a saved IQ file in Baseband File Player, or start live reception. Tune and adjust processing as desired, then click **Record**.
- Click **Stop**. By default a details window opens. Enter any station/call sign, city, state, country, band, propagation, distance, receiver/site, categories and notes that you want.
- Frequency is filled from SDR#; entries accept Hz, kHz or MHz. Propagation suggestions follow MW versus FM/NWR and also accept your own text. Distance accepts km or miles. Custom searchable fields use one `key=value` pair per line.
- **Save Tagged MP3** writes the completed MP3. **Keep Draft for Later** retains temporary audio/details so the catalog can reopen them. No station identification or propagation type is guessed from the signal.
- Artist defaults to the station/call sign plus location. Title defaults to frequency and reception UTC. Enable **Customize Artist / Title** for your own text. Notes, categories and other catalog fields remain embedded regardless.
- The initial MP3 bitrate is 192 kb/s; choose 96, 128, 192, 256 or 320 in details. A saved MP3's details can be retagged without re-encoding its audio. Changing bitrate on an existing MP3 is intentionally unavailable in this preview.

Example filename: `20250414_104000Z_940-kHz_WYLD_<unique-id>.mp3`. Its UTC date refers to reception, even when the aircheck was extracted months later. Completed MP3s use UTC reception-day subfolders. File system creation/modification dates are not the reception clock.

Only MP3 audio is retained after a successful export. Recording first uses a temporary floating-point WAV in `.pending`; that file is removed after encoding, tag verification and a decoder-read check succeed. An encoding/storage error retains the source audio and reports the failure. Draft JSON files are functional recovery metadata, not IQ recorder debug sidecars. Do not delete `.pending` while it contains wanted drafts. Original IQ files are never modified.

## What audio is recorded

The audio hook is appended at MonitorAF when recording starts, after already-registered audio processors. In the tested pipeline this captures processed demodulated audio, including preceding AAP/Neural NR processing, rather than raw IQ or the Windows speaker mix. Other applications, system sounds and external alert playback are not mixed into it. Native SDR# output gain, mute and native output panning occur after this hook and are not baked into the MP3. AAP panning already applied before the hook is captured.

Normal mono/stereo/binaural modes are supported. Plain RAW I/Q output is refused. Custom demodulators using SDR#'s RAW-audio mode, such as the AM Stereo plugin, can supply decoded audio; this combination still needs field testing. Processing plugins that register a new hook after recording has started can change ordering; begin recording after enabling/configuring those processors.

Tuning/mode changes and stopping or pausing SDR# end the current aircheck so it keeps its original frequency/time context. Significant file seeks/loops or rewind jumps also end it. Start another clip at the new position. Timing is polled every 100 ms while recording; very small seeks can escape detection. Source position and the DSP/audio pipeline have buffering latency: no calibrated, sample-accurate UTC or sound-card latency correction is claimed.

Unknown IQ timestamps stay unknown. You can capture the audio, but must enter a full reception UTC date/time before export; the processing date is never silently substituted. Older dated-folder/local-time recordings reuse the Clock recording-time-zone and repeated-DST-hour preferences, or the PC's local zone when no override exists. UTC filenames are interpreted directly. Modern native-file playback, legacy DST conversion and delayed Live Rewind time are covered in the accompanying validation scope.

## Catalog

The default folder is the Windows user's Music folder under `DX Central Airchecks`. **Catalog Folder** selects another dedicated aircheck collection; it does not move old files. Keep the collection together and use **Refresh / Rebuild** after adding or moving recordings. The catalog discovers this plugin's embedded aircheck tags, including Unicode and custom fields, so the MP3s can rebuild their own catalog on another PC. MP3s made by other recorders without these tags are not automatically adopted in this preview. Preserve custom ID3 tags when editing files in other software.

- Search covers all catalog field values, including notes, categories and custom data.
- Field filters can be combined: Country equals, State contains, Band equals, Frequency Hz >=/<=, Propagation contains, Distance km/miles >=/<=, reception-date bounds and custom fields. Active filters are combined with AND. Use full UTC dates for date bounds.
- Click a column heading to sort it. Numeric fields use numeric comparison; Frequency sorts by Hz across displayed units. Additional fields are available by horizontal scrolling, and columns can be reordered.
- **Edit Details / Tags** revisits an entry, or exports a pending draft. **Export Catalog CSV** writes the complete catalog with custom fields for external use.
- **Play Selected**, **Pause / Resume**, **Stop Preview**, the position slider and preview-volume slider control catalog playback independently of SDR#'s source. SDR# can keep receiving; its audio is not automatically muted during preview. Preview volume changes this player's software gain, not Windows master volume.
- **Delete Selected** asks before permanently removing that aircheck/draft. Source IQ, parent recordings and other airchecks are kept.

The entire catalog metadata is embedded in each completed MP3 using standard ID3 Artist/Title/Comment plus custom tags. Custom details include reception UTC, frequency, location, propagation, distance, source IQ reference, categories, notes and a versioned catalog record. Copying those MP3s preserves their data; a separate database is not required. Metadata includes source/reference paths and notes supplied during capture, so review them before sharing if appropriate.

## Trim

**Trim to New Copy** accepts start/end offsets in seconds and creates another draft. It preserves the original audio, advances the new reception timestamp by the trim start, and retains the parent aircheck ID. Edit/export the resulting draft from the catalog.

A saved MP3 must be decoded and re-encoded to export a trimmed copy; this is not a lossless MP3-frame cutter. A draft can be trimmed before its first MP3 encode. MP3 encoder/decoder priming and playback buffering can introduce timing differences; trim offsets describe the decoded audio selection, not a calibrated RF sample boundary.

## Storage, recovery and limits

Audio capture uses SDR#'s native float circular buffer and a dedicated writer. MP3 encoding, tag operations and catalog scanning run off the DSP thread. A full queue or write/rate failure ends capture and reports the condition instead of silently joining across a missing interval. The default queue holds approximately 11.9 seconds at 44.1 kHz stereo. Temporary WAVs receive periodic header updates and finalization on a handled stop; a crash can still require recovery of a partial file or queued audio.

The temporary WAV has a conservative approximately 2 GiB safety limit (about 101 minutes at 44.1 kHz stereo float). Reaching it stops that aircheck for export. Long unattended audio recording and NAS failure recovery are not established by this preview's short local-disk tests. Keep backups of important MP3s and their embedded tags. An additional SDR# instance can share a catalog folder, but simultaneous edits of the same MP3 are not merged; refresh after changes.

For an explicit portable/test location, set `SDRSHARP_AIRCHECK_FOLDER` before launching SDR#. Windows Media Foundation MP3 encoding/decoding must be available. Missing codecs or file-access failures are reported while retaining the draft; no codec installer is run by the plugin.

## Validation and build

See VALIDATION.json for the native SDR# checks, controlled signals, processing-order tests and actual limitations. The native test host is separate from the user's installation. The package contains no recording fixtures, SDK copies, test hooks or personal configuration.

The source ZIP includes Aircheck and its linked Shared/IQReview source. Place these beside `lib` in the Airspy VDK, follow its test-runtime setup, and run `dotnet build -c Release` in Aircheck with the .NET 10 SDK. NuGet restores the pinned NAudio dependencies; the VDK SDK references remain compile-only. IQ Review is not a runtime DLL dependency.

NAudio 2.3.0 supplies managed Media Foundation and playback wrappers; Windows supplies the MP3 codec. See [NAudio's encoder documentation](https://github.com/naudio/NAudio/blob/main/Docs/MediaFoundationEncoder.md) and [Microsoft's MP3 encoder documentation](https://learn.microsoft.com/en-us/windows/win32/medfound/mp3-audio-encoder). NAudio is MIT licensed; its notice is included in NAudio-LICENSE.txt. See LICENSE.txt for the separate Airspy VDK license and ecosystem restriction. Keep both notices when redistributing.
