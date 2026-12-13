# CD Pipeline Collection downloads

**Updater stuck in v1.5.0 or v1.5.1?** Use the [v1.5.6 download](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/v1.5.6). Force Quit the stuck Pipeline app and its ApplicationUpdateInstaller helper, then replace only the app in Applications. Keep Application Support, Keychain, and all media. Version 1.5.6 includes the corrected updater and passed the complete GitHub build and test checks, including a real helper replacing and reopening a signed test app.

[Download the latest release](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/latest)

Public downloads for CD Pipeline Collection and its three standalone tools. Source code is maintained separately in a private repository. No GitHub account is required to download a published release.

## Current collection: v1.7.0

The collection now contains only **Extension Updater, Proxy Generator, and Folder Builder**. All three workspaces open at launch, with Extension Updater selected. Auto Ingest, Auto Upload, and Integrations are removed from the application and new standalone packages.

Existing folder and proxy settings, saved queues, credentials, and media are preserved. The removed features do not start background workers or account setup in this version. Older standalone apps and historical downloads are left in place; those older apps are not part of the new collection.

Use **application menu → Check for updates… → Install and restart**, or [download v1.7.0](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/v1.7.0). The collection and all three standalone apps use the existing signed updater. Offline host installers now include Premiere **1.0.18** and Resolve **1.0.8**; the host extensions retain their CD PP EXT and CD RESOLVE EXT names.

The complete local release checks, anonymous public-download verification, and temporary updater installation checks passed. Live NLE rendering and storage performance depend on the editor and media environment.

## Earlier releases

### Auto Upload AAF audio fix in v1.6.2

Auto Upload now ignores the generated WAV names seen during Premiere AAF export: a complete 8-4-4-4-12 hexadecimal ID, optionally followed by an underscore and digits, ending in `.wav` (case-insensitive). These component files stay out of the queue and manual-review list. Normal named WAV mixdowns, finished AAFs, GUID-named videos and packaged ZIP deliveries remain eligible.

Matching unfinished saved entries are automatically skipped and hidden when the updated app owns Auto Upload. IDs and remote checkpoints remain saved; completed history stays intact. Approval, Retry and processing cannot revive excluded components. The filter does not delete local or remote files. An already-sent object remains online.

The scanner preserves directory, package and shortcut boundaries while avoiding size/date checks for excluded WAVs. It also fixes a directory-enumeration call that could skip normal sibling folders after a shortcut. Isolated regressions cover 1,000 generated WAVs, normal delivery, old queues, ownership and late upload completion.

**Pause watching**, let the current upload finish or skip it as appropriate, then use the **application menu → Check for updates… → Install and restart**. Resume watching afterward. [Download v1.6.2](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/v1.6.2) includes the collection and five standalone apps. Release checks, signed public downloads and all six temporary updater-install tests passed.

### Simplified collection in v1.6.1

Production Tracker and Storage Manager are removed from the collection and new standalone packages. All six remaining workspaces open at launch: **Auto Ingest, Auto Upload, CD PP EXT, Folder Builder, Proxy Tree, and Integrations**. Auto Ingest is selected first. Retired source archives, preferences, credentials, media and older public downloads are preserved.

Auto Ingest monitors new drive mounts according to your saved automatic-copy setting; launching the app does not queue already-mounted drives. Auto Upload watching, Folder Builder creation and Proxy Tree encoding still use their existing Start/Create controls. Standalone apps activate only their own tool. If another app already owns a feature, the other workspaces still open and the blocked feature can be retried.

The shell builds screens as you visit them, retains visited screen state, and coalesces status changes so progress updates do not refresh every tab. Auto Upload adds discovered files in batches and uploads ready jobs serially without the previous five-second gap; its read-only discovery continues during a long upload. Existing-file approval, settling, pause, skip, retry timing and resume checkpoints remain. A 1,000-file synthetic scan produced one queue update rather than 1,000.

Proxy Tree coalesces progress with indexed row updates. Folder Builder caches unchanged previews and checks mounted destinations off the UI thread. CD PP EXT fetches signed metadata/signature pairs concurrently with the same verification. Auto Ingest's existing bounded-memory, no-overwrite and thermal-pressure controls remain. Encoding quality/concurrency defaults were not increased. Integrations now offers the Slack, Dropbox and Adobe connections used by the remaining features; quitting it drains account-only tests before releasing access.

[Download v1.6.1](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/v1.6.1), or use **Check for updates… → Install and restart**. The existing updater accepts the smaller signed feed, so a working v1.5.2+ installation needs no delete/reinstall. Offline Premiere **1.0.15** and Resolve **1.0.5** installers are included. Automated local release checks and anonymous public-download/update-fixture verification pass; live provider/SMB throughput, hardware temperatures and NLE behavior still need validation in your environment.

### Fewer Keychain requests in v1.5.6

Saved integration credentials now share **one protected macOS Keychain entry**. Background token renewals, account checks, and automatic setup cannot open password dialogs. When access is blocked, use **Integrations → Restore saved connections**. Standalone recovery checks only that tool's relevant accounts. Explicit recovery verifies both read and update access by saving identical credential values; macOS may request approval separately for these operations. Canceling an access request stops further recovery requests.

The first recovery from older releases may still ask for each old saved item. Choose **Always Allow** in the macOS dialog to reuse access for the installed app. Subsequent releases use the combined entry, reducing per-account approvals. Development signatures can still need approval after an update, and each standalone app may need its own approval. Eliminating update reauthorization requires a consistent signing certificate.

Credentials remain in Keychain. The app preserves old entries for recovery, records disconnects so old tokens cannot reappear, and protects concurrent saves from different Pipeline apps. The coordination file contains only an opaque cache revision; no credentials are stored in plaintext or exposed to all apps. The apps do not change system Keychain security settings or ACLs.

Version 1.5.6 also fixes a status-file race in the updater that could falsely report unsafe permissions while the helper replaced a valid acknowledgment. It retries only detached reads and keeps the security checks in place.

That earlier release included the collection and all seven original standalone apps; v1.6.1 provides the five retained tools. Use **Check for updates… → Install and restart**, then **Integrations → Restore saved connections**. Missing, expired, or revoked provider connections may still need sign-in. Isolated credential, cancellation, renewal, and regression checks pass without reading real accounts or sending messages.

## Choose your app

- **CD-Pipeline-Collection-Installer**: one window with Extension Updater, Proxy Generator, and Folder Builder.
- **CD-PIPELINE-STANDALONE-APPS**: the three independent apps; install only the tools you need. Each uses the CD logo with its feature name underneath.
- **CD-Pipeline-extensions / folders / proxies**: individual app ZIPs. The `collection` ZIP is the app-only version of the master installer.
- **CD-PP-EXT.zip**: Premiere panel installer.
- **CD-RESOLVE-EXT.zip**: separate native DaVinci Resolve Studio 21.2+ integration installer, with Exporter, Proxy Swapper, Local Relink, Online Master, Multicam Sync, and Project Media. Automated mock-host checks pass; live Resolve relinking/rendering still needs validation on a project copy.

Mac apps require **Apple Silicon and macOS 14 or later**. Extract the ZIP and move the app into Applications before opening it. Proxy encoding requires a compatible FFmpeg installation with VideoToolbox support. Resolve installation obtains its matching native bridge from the user's installed Resolve SDK; no Blackmagic SDK binary is redistributed.

## Proxy Swapper timeline update

Premiere **1.0.11** adds **Swap scope → Timeline** alongside Entire project and Project bin. Choose a timeline, then use either **Use raw media** or **Use proxies**. Only verified current-project sources used by that timeline are targeted, including exposed local nested timelines. Repeated audio/video uses are deduplicated. A shared source also changes in other timelines using it; foreign or unverified Production references stay skipped with localization guidance.

Progress now updates after each file and shows the direction, current source and replacement path, processed/total counts and elapsed waiting time. Older versions update after ten native relinks, which explains jumps such as **170 → 180**. A slow-file message does not retry or claim to interrupt Premiere. **Stop** waits for the current native operation to return and preserves the actual processed/remaining counts. The live log is bounded, while the persistent recovery journal records each file before and after relinking.

Premiere’s media loading, conforming and storage waits can still take time. Adobe recommends a fast local SSD for each workstation’s Media Cache, including shared-storage workflows. See [Adobe’s shared-storage guidance](https://helpx.adobe.com/in/premiere/desktop/collaborate-with-others/collaborate-using-productions/general-best-practices-for-using-productions-on-shared-storage.html).

## Faster bin sync: Premiere 1.0.18 / Resolve 1.0.8

Watching normally checks for new files about every **2 seconds instead of 30**, with adaptive backoff for slow folders. Idle checks use lightweight project identity rather than repeatedly walking the Media Pool. Resolve imports full files in groups of up to **50 per target bin**, while preserving exact-path deduplication, verified backups and source/bin/project checks.

Folder scans reuse verified ancestry within each scan and overlap a maximum of four metadata reads. The five-second settling requirement and fresh import-time verification remain. Existing files still require manual approval; manual and background-watch scans remain independent. This release includes the prior WAV-import and expired-scan repairs.

Controlled regression fixtures: 100 same-bin files use **2 native import calls instead of 100**; ten idle watches on a mocked 1,000-clip project make **zero Media Pool inventories**; a disposable 1,000-file nested folder scan uses **1,671 metadata calls versus 4,960 before**. These counts do not promise equivalent real-drive speedups. Source writes, SMB, backup export and Resolve’s media processing still affect completion time.

[Download the faster bin-sync update](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/extensions-2026-12-04-01), or use **CD PP EXT → Check for updates**. Quit the relevant editor before installing. The 347 Tool Box checks and full committed local extension checks pass; anonymous downloads pass the production updater’s signature, checksum and package validation. Live import throughput remains unmeasured. The current application release is **v1.7.0**, which bundles these host installers.

## Folder sync repairs: Premiere 1.0.17 / Resolve 1.0.7

Resolve now imports ordinary full audio/media files through the Media Storage route used in Blackmagic’s supplied Workflow Integration JavaScript example. This addresses the **Invalid StartIndex or EndIndex** error seen with WAV files. Tool Box, Multicam Sync production audio and Project Media copies use the repaired route. No image-sequence frame ranges are guessed and no automatic import retry is added.

In both extensions, background watching keeps a separate scan from the manual list you are reviewing. Watching no longer expires selected manual files. Import is enabled only after actual selection; an import attempt consumes and clears that reviewed list, and a failure asks for a fresh scan. Stop/cancel and expiry prevent stale or late imports. Existing additive behavior, exact-file checks, project guards and verified backups remain.

[Download the repaired installers](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/extensions-2026-12-03-02), or use **CD PP EXT → Check for updates**. Quit the relevant editor before installation. Use this current GitHub download rather than the older offline installers bundled in application v1.6.2. The current application release is **v1.7.0**.

The 311 Tool Box checks and complete committed local extension release checks pass. Anonymous downloads match the published source files and pass signature, checksum and package verification. Live editor validation of the repaired import route remains pending; first use should be on a project copy. No real project or source media was changed by the automated tests.

## Tool Box: Premiere 1.0.16 / Resolve 1.0.6

A new **Tool Box** tab groups independent CD editing utilities in both extensions: searchable commands and saved chains, additive folder-to-bin watching, reusable source-file shelves, batch timelines, timeline duplication, folder bookmarks, manual session logs and panel shortcuts.

Folder watching is explicit. Files already present when watching starts remain for manual import; only later settled arrivals import automatically. Incomplete scans, changed projects and import errors stop watching. No source files or existing bins are deleted, moved or overwritten. Timeline changes require verified project backups.

Resolve additionally offers native still export, supported native effects on selected ordinary clips, and selected multicam flattening on a verified separate timeline copy. The original timeline is retained and restored. Premiere frame export and arbitrary effects remain native editor workflows. Clip shelves store ordered file references, retain current source marks, and do not certify independent Premiere Production ownership; use Project Media for ownership audit/localization.

These utilities cover supported scripting workflows and are not full replacements for third-party plugins. Advanced generic unnest/unmerge with effect/keyframe preservation, animated anchor compensation, custom GPU effects, clipboard insertion, global shortcuts/control-surface hooks, .kys conversion and gamification are not included.

[Download Tool Box](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/extensions-2026-12-03-01), or use **CD PP EXT → Check for updates** in the collection or standalone app. Quit the relevant editor before installing and reopen afterward. No collection reinstall or GitHub login is required. The current application release is **v1.7.0**, which bundles Premiere 1.0.18 and Resolve 1.0.8.

The 240 new Tool Box checks and full committed extension release checks passed locally. Anonymous downloads passed the production updater's pinned signature, checksum and package checks; every packaged source file matches the release commit. **Live editor validation remains pending; first use should be on a project copy.**

## Earlier extensions: Premiere 1.0.15 / Resolve 1.0.5

**Exporter creates missing delivery paths.** Both plugins show the exact destination before export. Missing project/category folders are created only when **Export** or **Queue export** is clicked, under the selected existing export location. Searches and previews are read-only. Existing numbered EXPORTS containers are reused where unambiguous; multiple matches still require a choice. If no project path exists, select an existing drive/folder to anchor the proposed `EXPORTS / project / category` route. Partial searches do not silently invent a destination.

Folder creation rechecks the current project/timeline and the identities of the existing anchor and path components. A disconnected share, replaced folder, symlink, conflicting file or permission failure stops creation. Missing mounts are not recreated as local folders. Existing output names retain collision numbering. Resolve queues first and renders only after **Start queued render**.

**Proxy Swapper ignores audio.** Standalone audio files and project items explicitly identified by the host as audio-only are excluded before matching and relinking, in both directions and all supported scopes. Video with embedded audio remains eligible. Audio-only subclips do not blacklist a shared physical AV file used by a video item. Premiere’s unavailable media-type metadata cannot prove an unknown container is audio-only; its existing video-extension fallback remains, without adding per-file probes.

**Premiere Project Media is simpler.** Two buttons, **Scan media** and **Import media**, sit above a selectable text report of affected timelines, outside clip-use counts and separate review counts. Exposed multicam/nested contents are checked recursively with repeated dependencies counted once per reachable timeline. Import targets supported affected ordinary files only inside verified current-project timelines, saves a verified project backup, and automatically scans again. Stopping the follow-up scan retains completed import counts and the backup path. Original footage stays shared on disk.

Multicam containers and underlying media are checked separately. Current-project containers stay intact. Foreign, unverified, hidden, cyclic or incomplete containers require native review because the host cannot fully expose angle/audio-follow state to certify automatic replacement. Import/copy the source sequence with Premiere, check camera choices/audio, localize internal Source Clips with **Edit → Generate Source Clips for Media** as appropriate, then rescan. Keep multicams unflattened. Hierarchy matches alone cannot certify independent Production ownership when Premiere hides the relationship.

**Publishing now uses verified local builds.** The release Mac runs the committed checks before upload and binds the result to the exact source commit and upload hashes. Normal source pushes do not start hosted GitHub builds; the optional workflow is manual-only. Signed installers and update metadata remain in this public repository while source code stays private. Existing signature, checksum, identity, draft and latest-app protections remain.

[Download this extension update](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/extensions-2026-11-25-01), or use **CD PP EXT → Check for updates**. Quit the relevant host before installing and reopen afterward. No collection reinstall or GitHub sign-in is required. The **v1.6.1** application includes these Premiere 1.0.15 and Resolve 1.0.5 offline installers. Local automated checks and public download verification pass; **live host rendering, SMB behavior, camera-angle playback and audio routing still need validation on a saved project copy**.

## Earlier reporting tools in v1.5.5

Production Tracker and Storage Manager described below are retired from v1.6.1. This section documents older downloads only.

**Production Tracker and Storage Manager email tests are fixed.** Both now have **Test email connection**, which sends a short message to the tool's configured recipients and shows progress and a result. This test does not wait for Google Sheets, drive scans, OFTV, or Slack. Storage Manager can test email during a drive scan.

**Send test report** remains separate and prepares a fresh full report. Production refreshes Google Sheets first; Storage scans its drives. A full Storage test is disabled during an active scan so a click is not silently ignored.

Messages now use Apple Mail's supported text body and attach the complete formatted report as **Report.html**. Storage also attaches its charts and embeds them in the HTML report. The apps require an explicit successful response from Mail before reporting acceptance; failures do not consume the scheduled email success marker. Requests run outside the app's UI thread, have a time limit, and stop when their tool closes.

Set up an enabled sending account in **Apple Mail** and allow the Pipeline app under **System Settings → Privacy & Security → Automation → Mail**. The Google integration connects Sheets; it does not configure email sending. If Mail accepts the message but it does not arrive, check Mail's Outbox and Connection Doctor. If a request times out or is stopped, check Outbox before retrying to avoid duplicates.

Isolated Mail delivery, AppleScript compilation, Production report and lifecycle checks pass. The initial setup probe and a later live connection test both timed out; **inbox delivery has not been confirmed**. Check Mail's setup/sign-in prompts, Automation permissions, and Outbox before retrying. The update now displays such failures clearly. Existing accounts, settings and media are preserved. Collection and standalone apps update through **Check for updates… → Install and restart**. Premiere 1.0.7 and Resolve 1.0.2 installers remain unchanged.

## Multicam Sync in v1.5.4

Premiere **1.0.7** and Resolve **1.0.2** add **Timecode + waveform** as the default Multicam Sync mode. Recorded timecode narrows the search, and local audio comparison checks independent sections of the camera's scratch audio against production sound. **Waveform only** handles missing or unreliable camera timecode; **Timecode only** keeps the faster metadata-only workflow.

- Preview the entire imported project or filter to a footage folder, and choose the production-audio location separately.
- Review match confidence, offsets, conflicting timecode, incomplete searches, and audio drift before creating timelines. Weak or ambiguous matches remain in review. No automatic audio stretching is applied.
- Matching is local, uses one audio-decoding process with bounded memory and search time, and has a **Stop matching** control. FFmpeg and FFprobe are required for waveform analysis; timecode-only mode does not decode audio.
- Create new synced timelines with each camera on its own track and the matched production sound. Known slow motion, clips without embedded audio, and confirmed production-audio nonmatches go to B-roll. Missing metadata or an incomplete search stays in review.

Placement is accurate to video frames; this is not sample-accurate audio alignment. Preview does not modify source media. Creation retains a project backup and adds new generated bins/timelines. Do not switch projects or timelines during creation. Generated-media tests and automated host tests pass; **live Premiere XML import, Resolve timeline creation, and production-audio channel playback still need validation on a project copy**.

These host installers are available as an [independent extension update](https://github.com/hank-creativedynamic/CD-Pipeline-Releases/releases/tag/extensions-2026-11-18-02). Use **CD PP EXT → Check for updates** in the collection or standalone app. An installed v1.5.3 collection can update the extensions without reinstalling the collection. The v1.5.4 collection also includes the new offline installers.

That earlier release opened with no tools running; **v1.6.1 opens all six retained workspaces** with Auto Ingest selected. Exporter drive search lets you choose a drive or folder, including a mounted SMB share, then select the matching project delivery path.

## Updates

Use **v1.5.2 or later** for the corrected updater. Versions before v1.5.0 lack it; v1.5.0 and v1.5.1 need the recovery replacement above. After that, use the app's **Check for updates…** menu and **Install and restart** when ready. Each standalone app updates independently.

The apps verify the publisher's signed update feed, the download checksum, app identity, and code signature before replacement. Installation waits until the app is idle, preserves a backup, and leaves user settings and media outside the app bundle. Automatic checks notify you; installation requires your action.

Starting with **v1.5.1**, Premiere and Resolve extension updates come directly from this GitHub repository. In v1.7.0 open **Extension Updater → Check for updates** in the collection or standalone app. Editors enter no update URL or publisher key and need no GitHub sign-in. Quit Premiere before its explicit update action; Resolve uses the verified installer download and its extracted installer command. Signed extension-only releases can update host tools independently while the latest application release keeps serving app updates.

The app bundles currently use local development signatures and are not Apple-notarized. macOS may require approval to open a trusted download. Version 1.7.0 has no integration setup or recovery page and leaves existing Keychain credentials in place.

Do not edit or replace published release assets. Future versions receive a new version tag, signed feed, and app downloads.
