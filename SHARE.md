# Cue Room — share invite (prepared 2026-10-25, updated for build 7)

Live: https://joshuagwatts.github.io/cue-room/ — build 7 HOLD TOGETHER shipped 2026-12-10 (the room now waits out ads together — Joshua's call). Build 6 (2026-10-29) was the iPhone pass. Build 5 AdWatch verified live 2026-10-27 (served bytes == local, Pages commit 95f7c095, per memory/2026-10-27.md).

Build 2 note: Google Drive files now stream through the resolver worker — build 1 wrongly skipped public Drive files (Drive's download host blocks cross-origin playback in Chrome even when a file is public). Fixed and verified on the live site with a real public Drive file.

Build 3/4 notes (current behavior): drift under 1 second is left alone — no seeks, no speed tricks; over 1 second gets one clean seek, then a 15s hands-off window; sync never fires while a track is buffering. One guest's broken player can no longer skip the song for everyone — the host only advances on 2 different people's error reports or its own stuck player, and phone clock skew is measured and corrected.

Build 5 note (AdWatch, 2026-10-27): build 3's ad detector genuinely failed live — it adopted the ad's length as the track length during pre-rolls. AdWatch (shared by the YouTube and SoundCloud players) only adopts a duration when the needle sits on the room timeline, reports no position during an ad, stands the watchdogs down instead of skipping, and does one clean seek back when the ad ends. Proven on 7 synthetic ad streams + a real YouTube smoke test; a REAL ad break is still unproven — sandbox players draw no ads, so a real hangout is the live proof. Honest limit: while one person sits through an ad, the room plays on without them; the ad can no longer drag, skip, or desync anyone, and they snap back when it ends.

## Paste-ready text for friends

Made a thing for hangouts — Cue Room. One shared queue, everybody hears the same track at the same time:

https://joshuagwatts.github.io/cue-room/

Open it, tap Create a room, I'll show a QR — scan it and you're in, no app / no account. Anyone can add a link (YouTube, SoundCloud, Bandcamp, Drive, direct files). Spotify links get swapped to the same audio on YouTube automatically. Skipping takes 2 votes, so nobody hijacks the queue.

## First-test checklist (2 phones is enough)
1. Phone 1: create room, note the relay count label (want 3/3).
2. Phone 2: scan QR (code is in both ?room= and #room= so it survives messaging apps).
3. Phone 2: add a YouTube link — should appear on Phone 1 and play in sync.
4. Phone 1: vote skip once — should NOT skip. Phone 2: vote skip — should skip.
5. Paste a Spotify link — should offer the same-audio YouTube swap card, not queue Spotify.
6. Add a public Google Drive audio file — should PLAY (not skip). This is the build 2 fix: if it skips, note the exact on-screen message — that's the regression signal.
7. Let both phones play a full track — positions should sit well under 1s apart with NO visible seek jumps; if one phone drifts past 1s, expect exactly one clean resync, then hands-off.
8. On one phone only, break a track (paste a dead link) — the room should NOT skip for everyone on that single report; a second distinct report is what advances the room (build 4 rule).
9. THE BUILD 7 TEST (supersedes the build 5 test) — queue a popular YouTube track likely to draw a pre-roll or mid-roll ad (and later a SoundCloud track). When an ad hits one phone: the WHOLE room should hold — the other phone pauses, a banner names the person we're waiting on ("Holding the moment — waiting on ___"), the victim's phone says the room is holding with them. When the ad ends (or they hit Skip), everyone resumes from the same moment, together. Nothing should skip, jump, or drift apart. If anything yanks, note exactly what happened on each phone — that's the report that traces it.
