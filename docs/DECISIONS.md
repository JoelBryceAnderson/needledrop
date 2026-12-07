# Decisions

## Made in Milestone 1

**One Swift package with a target per module, plus an xcodegen app project.** You get
module boundaries and `swift test` without a workspace with many packages. The app needs
a real bundle (mic usage string, entitlements, and an App ID for ShazamKit), so it lives in
a generated Xcode project that depends on the package. The generated `.xcodeproj` isn't committed.

**Not sandboxed.** The archive writes to external drives and NAS paths. Under the sandbox
that means security-scoped bookmarks and re-prompts. This is a personal appliance, so it
uses hardened runtime with the `audio-input` entitlement and no sandbox.

**Side detection uses the 100 Hz – 5 kHz band, median-filtered, gated by spectral flatness.**
The band excludes rumble and most hiss. A 300 ms median removes crackle and the needle-drop
thump. Flatness tells groove noise (≈0.35–0.56) from music (≲0.1), so loud surface noise
can't start a side either. A needle lift is a fast drop *to below the surface-noise floor*.
That's how a song that stops on a hit (a fast drop back to groove noise) is told apart from the
needle coming up. All thresholds can be changed live in Settings and from the CLI.

**Tempo uses multi-band spectral flux plus autocorrelation, with a prior centred on 120 BPM.**
With flux over the whole band, a snare backbeat dominates and the tempo comes out halved.
Averaging flux within lows, mids and highs separately fixes that. The beat clock is a simple
PLL nudged by onsets. It's good enough to drive visuals, not to do beat-matching.

**Ring buffer drops a whole block on overflow and counts it.** It never blocks the capture
thread. It holds about 21 s at 48 kHz, so overflow means the analysis thread stalled. The count
shows on the overlay in red. Replay waits for space instead of dropping.

## Made in Milestone 2

**The session machine is a pure reducer driven by audio time; the `Engine` actor runs it.**
Inputs are side events, 4 Hz ticks from the pipeline, matches and track durations. Outputs
are effects: open/close a matching window, track changed. With no clocks or I/O in the
machine, the brief's state machine is unit-tested directly. Because time is audio time, a
40× replay gives the same transitions as real time.

**Matching windows, not continuous matching.** Shazam is fed only while a window is open
(15 s maximum). Windows open at side start, after a gap, every 25 s while a track plays, and
3 s after the track's known end (from the iTunes duration). That's enough to catch segues and
correct drift without streaming to ShazamKit all side long. After 45 s with no match the track
is marked unidentified, and the visuals carry on audio-reactively; retries continue every 30 s.

**Playback clock:** anchors from matches. The rate is 1 + Shazam frequency skew until
anchors span 40 s, then a least-squares slope (clamped ±6%). Corrections under 3 s are
slewed in over 2 s so lyrics never jump. Bigger ones snap, because that means the needle was moved.
Confidence falls with staleness and with the size of the last correction.

**Recognition results go through the pipeline's event stream** (`ListeningPipeline.post`),
not a separate stream. With two streams, a match could be applied after the gap that
followed it whenever the consumer lagged.

**`.finished` is reported only after the ring buffer drains.** Before this, the end of a
replay (including the side end in its trailing silence) could be lost.

**Metadata:** iTunes lookup by Apple Music ID, falling back to a scored search that
prefers exact title and artist and the original album over compilations. Album names are
stripped of "(Remastered)"/"(Deluxe)" suffixes. Artwork is the 1200×1200 rendition, cached per
album, and all metadata is cached on disk, so a familiar record never hits the network.

## Made in Milestone 3

**Render at 480 lines, scale up bilinearly.** The scene goes to an `rgba16Float` texture
480 px tall, with its width following the display's aspect. A second pass upscales it to
the drawable. This answers the "crisp at composite" open question: designing at the
resolution that actually reaches the TV keeps detail honest, and the upscale is naturally
soft. `internalHeight` is a property, so an HDMI TV could use native resolution later.

**Shaders compile from source at runtime** (`makeLibrary(source:)`), the same path
Claude-generated shaders will take in M6. The renderer test compiles them, renders frames
offscreen and checks the output isn't black, white or flat. That's the beginning of the M6
shader validator.

**Living cover uses Vision's foreground-instance mask, not a depth model.** It runs offline
and ships with the OS. It produces two layers (subject and background), and the bass
pushes them apart. Covers with no clear subject (typography, abstract art) get no mask and
drift as a whole. A Core ML depth model (Depth Anything) is still the upgrade path if
two-layer parallax looks too flat on real covers.

**Palette gradients run in lightness order and sweep back and forth.** In dominance order,
adjacent palette entries can be cream and black, which drew thin dark veins: exactly the
fine detail composite turns to mush.

**Audio drive is auto-gained per band.** Each band is scaled against its own decaying peak
(24 dB range, 6 dB/s release), and anything under −60 dB is zero. Quiet records move the
picture as much as loud ones, and groove noise between tracks stays dark.

**Transitions run on wall-clock time; looks are per album.** Tracks from the same album
don't crossfade. A new album crossfades over 3 s. The picture holds for 20 s after the
music stops (a flip, a lift), then fades out over 4 s. Text (the lower-third caption) is a
SwiftUI overlay for now. Lyrics in M4 will move text into Metal, as recommended below.

## Made in Milestone 4

**Output latency.** The room hears the record through TV → Apple TV → AirPlay →
HomePods, typically about 2 s after the Mac's interface does. The pipeline keeps the last
5 s of per-hop features (`FeatureHistory`). The visuals and lyrics read them at
"now − output latency", and the lyric position is taken from the playback clock at that
same delayed audio time. The latency is a setting (0–4 s), tuned by eye against the beat
dot. It defaults to 0 because it depends on the room.

**Lyrics are rendered in Metal, one texture per line.** Each line is set once with Core
Text (heavy rounded type, wrapping to two lines then shrinking), at twice the internal
resolution, and mipmapped. The shader takes its drop shadow and glow from the blurred mip
levels, so text composites into the scene and gets the same low-res treatment as
everything else. A glyph atlas is only needed for the per-word animation planned in M7.

**One kinetic style ("drift").** A line rises in over 0.4 s, floats, swells with level
and beat, then drifts up and dissolves over 0.5 s as the next line arrives. When a track
has synced lyrics, the cover shrinks and lifts to leave the lower band free, easing in
over about a second.

**LRCLIB:** an exact `get` (artist, title, album, duration) first; on a 404, a `search`
that prefers synced results within ±5 s of the track's length. Hits are cached forever,
"not found" for a week, and network errors aren't cached. Instrumentals show nothing. Plain
(unsynced) lyrics are fetched but not shown: a static block of text on a TV isn't the
experience. Lines are hidden while the playback clock's confidence is very low.

## Made in Milestone 5

**Recording is another observer on the analysis thread.** `SideRecorder` always keeps 6 s
of audio, so a recording starts 1 s before the detected side start (which is confirmed
~1.5 s after the music begins). It writes a float32 CAF at the source rate from a private
queue, so the analysis thread never waits on the disk. A 0.1 s RMS envelope is recorded
alongside, for splitting.

**Splitting** (`TrackSplitter`, pure, fixture-tested):
1. Cut at the middle of each detected gap.
2. Give each identified track the segment it was current in. A segment with no track whose
   neighbour should still be playing (by its iTunes length) was a quiet passage, so merge it
   back. Slow intros merge forward the same way.
3. A segment holding two tracks is a segue: split near the later track's clock start,
   snapped to the quietest point within ±4 s. With no ≥6 dB dip, the boundary is marked
   uncertain, which also goes in the file's comment tag.

**Encoding:** ALAC `.m4a` or FLAC at the source rate, with a 24-bit target and 5 ms fades at
the cuts. M4A gets iTunes atoms via an AVFoundation passthrough export. FLAC gets Vorbis
comments and a picture block written directly, because AVFoundation can't tag FLAC.

**Dedup ("keep best") is per track identity:** no clipping beats clipping, then the higher
RMS wins. A worse new recording is discarded; a better one replaces the old file. Unknown
tracks are always kept, under `Unknown/<date>/`.

**Plays are logged even with archiving off**, along with album artwork, for the library
wall in M7.

**GRDB** is the only third-party dependency (7.x). The schema is album, track, side,
recording and play, with migrations from v1.

## Made in Milestone 6

**Raw HTTP to the Messages API.** Swift has no official Anthropic SDK. Requests go to
`claude-opus-5-5` by default (configurable), with:
- adaptive thinking (the model default) at `effort: high`;
- the style spec as structured output (`output_config.format`, JSON schema);
- the cover as a base64 image block;
- server-side refusal fallbacks (`fallbacks: "default"`).

`stop_reason` is checked before anything is read: a refusal or `max_tokens` is an error,
never a half-read spec. The API key lives in the login keychain, with
`ANTHROPIC_API_KEY` as a development fallback.

**What Claude controls:**
- palette;
- background: paper, googie, or a custom shader;
- fold angle and count, which also set the lyric composition;
- motion: speed, bass response, beat response, turbulence;
- typography: font, weight, case, and ink or typewriter animation;
- mode weights;
- mood.

Anything the schema can't express (hex colours, ranges) is validated in Swift and clamped.

**The shader sandbox:** Claude writes only the body of `customScene(uv, u, pal)`, against a
fixed contract of variables and helper functions. The body is:
1. screened: under 6,000 characters; no preprocessor, resources, `while` or `goto`;
2. compiled with an 8 s timeout;
3. rendered through a probe fragment (the background alone) at three times and audio states,
   rejecting NaN or infinite values and frames that are black, white or flat;
4. timed at 854×480 against an 8 ms GPU budget.

A failed spec or shader goes back to Claude once, with the exact reason and its own reply
echoed (thinking blocks included). A second failure keeps the rest of the direction on paper.

**Budget:** one request per new album. Directions are cached on disk with their history.
Re-roll asks for something different, passing the earlier moods, unless the look is pinned.
The extracted-palette look shows immediately and crossfades to Claude's direction when it
arrives.

**Googie is a built-in background,** not just a prompt: kidney shapes, crescent boomerangs,
eight-point starbursts and an atom motif in flat palette colour, with geometric uppercase
type. The Theme setting (Auto / Paper / Googie / Smoke) forces a look or lets Claude choose.

## Made in Milestone 7

**Word-level lyrics without a glyph atlas.** Each line is still one texture, but word *i*
is drawn with red = (i + ½)/n. The shader prints only the first *k* words, with a
fractional *k* fading the current word in. `WordTiming` shares a line's time out by
syllable count, then snaps word starts within 120 ms onto the beat grid. The grid is
projected from the tracked tempo and the last beat, into track time via the playback clock.

**Dissolve:** the cover is a 7×7 grid of triangular shards. An onset scatters them by
half the music's level (at most 0.6); they settle with a 0.35 s decay, and a beat pulls
them home. The shader finds each pixel's shard by undoing nearby shards' offsets.
Deliberately restrained: it was frantic at full strength.

**Virtual record** is drawn in flat vector style:
- wide groove bands, since fine grooves vanish at 480i;
- a fixed sheen while the disc turns, which is what reads as spinning;
- the art as the centre label;
- a tonearm whose stylus moves from the outer edge inward over a typical 22-minute side.

RPM is a setting. "Auto" means 45 for singles and EPs (four tracks or fewer, or the album
name says so) and 33⅓ otherwise. Speed can't be inferred from Shazam, which matches the
music at either speed.

**Side end:** motion and spin ease to a stop over 3 s and the colour drains, then
"Side X complete / Flip for side Y" is printed like the caption. Sides count A, B, C…
within a sitting; a gap of more than 15 minutes starts again at A.

**Library wall:** a SwiftUI view, rebuilt each time it appears so it reflects the latest
plays. Big tiles in three rows drift slowly sideways, with play counts, "most spun this
month" and "on this day". It fades in 25 s into idle, after the scene has faded. The
"When idle" setting can choose plain black instead.

## Made in Milestone 8

**Calibration is arithmetic on three measurements.** The setup assistant measures lead-in
groove noise (median), music (60th percentile) and needle up (median) of the gated
music-band level, and places the thresholds:
- **stop:** just above the noise;
- **start:** about 45% of the way to the music, at least 8 dB over the noise;
- **needle-up floor:** halfway between needle-up and noise when they're at least 6 dB apart.

It warns when the levels are too close to separate reliably. Gain advice aims for peaks
around −9 dBFS.

**Recovery:**
- a stall watchdog: no audio time advancing for 5 s while the source says it's running →
  restart, backing off 20 s;
- an input restart 2 s after wake;
- orphaned `.incoming` recordings moved to `Sides/Recovered …` at launch;
- the display kept awake (`idleDisplaySleepDisabled`) only while a side plays.

**Without a turntable, in order of preference:**
1. Apple Music or Spotify say exactly what's playing: their system player-info
   notifications, plus AppleScript for position, and to ask what's playing at launch or
   side start, because they only announce changes.
2. A song file's own tags.
3. Naming the track by hand.

Audio comes from a Core Audio process tap of everything except Needledrop. Streamed audio
is never archived. Metadata search must match both title and artist; an exact title alone
once let another artist's song win.

**CI** runs `swift test` and an unsigned app build on GitHub's macOS runners. Suites that
render skip themselves when the runner has no Metal device.

## Made in Milestone 9

**The picture holds still while a line is up, and moves between phrases.** A continuous zoom
cropped the words and never let them sit on their creases. Now a line comes down about 0.8 s after
it's sung, and the picture refolds and moves only in the gaps that leaves, settling 0.3 s before the
next line. Songs without timed lyrics cut every 4 bars, or early on a big swing in loudness.

**A now-playing strip, not a moving cover.** The small cover, title and artist sit bottom left on a
dark backing for the whole track. They're always readable and never in the way of the words.

**Each line chooses dark or light ink once.** Choosing every frame against paper whose light pulses
with the bass made lines flash.

**Claude scores each track from its lyrics** (`TrackScore`): sections with an energy, keyframes in
the gaps before chosen lines (named camera framings, crease count and angle, accent strip, palette
swap or mute, transition), and per-line emphasis, placement, animation and hold.
- **References are by line index and checked against the words,** not by time, so clock drift
  can't misplace them, and a different lyric version is realigned or dropped.
- **It's a plan, not control.** The engine keeps its guarantees whatever the score says. A
  keyframe whose gap is too short waits for the next long-enough gap.
- **Every score is dry-run before use** (`ScoreChecker`). The gap for each transition, and whether
  each treated line fits its composition clear of the strip, get checked. Claude gets one
  correction turn (the shader validator's pattern), then whatever still fails is dropped.
- **Sonnet 5.5 at medium effort by default.** It's text-only planning, so it doesn't need Opus.
  The album look stays on Opus because it reads the cover and can write a shader. Both models
  can be changed in Settings.
- **Cached per track and lyric version.** The album's next track is scored ahead of time.

## Made in Milestone 10

**Timed effects are one library entry each** (`Effect.Kind.info`): description, scope, beat range,
GPU cost and how strong it may be over a lyric line. Claude's prompt and schema, the dry run and the
renderer all read from it, so they can't drift apart. Effects are anchored to a lyric line plus beats,
like keyframes.

**Every theme places lyrics by what's on screen.** A 160×90 probe render of the background alone
(camera and letterbox included) is read back every few frames. Each theme proposes placements in its
own idiom, such as Googie's tilted signage or collage's pasted-down angles. The calmest spot wins:
- **Busyness is measured in colour, not lightness,** because navy beside purple is an edge.
- **Smaller wrapped sizes are allowed,** so on crowded grounds a line fits inside one shape.
- **The ink tone comes from the measured ground.**

Paper keeps its creases. The background holds still while a line is up, so a calm spot stays calm.

**Lyrics on busy grounds get a soft halo** in the opposite tone, as a backstop.

## Lights (Philips Hue and Apple Home)

**Talk to the bridge directly, no SDK.** Discovery uses Signify's cloud endpoint and Bonjour
(`_hue._tcp`) together. Pairing is the link button (`POST /api` with `generateclientkey`), and the
app and client keys go in the keychain, one item per bridge. REST calls trust the bridge's
self-signed certificate only when its common name is the paired bridge's id.

**What the light shows.** The sheet colour (palette sorted dark to light, index 3, as in the shader)
at the user's brightness, scaled a little by how light the colour is. When the music lifts (a short
loudness average well above the long one), the colour drifts toward the accent (index 4). Album
changes crossfade over 3 s in linear light.

**Pulses stay gentle.** A soft rise (70 ms) and a 300 ms fall after each beat, read through
`features(delayedBy: outputLatency)` like the visuals. There are at most 2.5 pulses a second (fast
tempos pulse every other beat), a pulse dims the light by no more than 35 %, and brightness never
changes faster than 6 per second. Motion › Still turns pulses off and Gentle halves them.

**Outputs.** An entertainment area streams over DTLS 1.2 (UDP 2100, PSK = client key, identity =
app key, `TLS_PSK_WITH_AES_128_GCM_SHA256`), resending the latest state at 50 Hz. If streaming
can't start (another app is streaming, or the pairing has no client key), the area's lights get
REST updates instead. REST stays within the bridge's limits: 10 light commands a second in all, with
lights sharing that in turn, and 1 a second for a room or zone. Rooms and zones only change colour.
Unchanged states aren't resent, and each command fades over the gap until the next.

**Apple Home through a Catalyst helper.** `HMHomeManager` is Mac Catalyst only (the macOS SDK marks
it unavailable to native apps), so `NeedledropHome`, a windowless Catalyst app (no Dock icon, a
scene with no window), holds the HomeKit entitlement and permission. Needledrop listens on a Unix
socket in its temp directory, launches the helper with the path, and the two exchange
newline-delimited JSON (`HomeLink`, a Foundation-only package target both build). The helper sends
the colour lights (lightbulb services with hue and saturation) and rooms, and resends them when Home
changes. It quits when the link closes. Colour only, at 2 updates a second: HomeKit has no fade time
and needs a write per characteristic, so faster only queues. The helper writes only the
characteristics that changed, and while it's writing it keeps only the newest command.

Xcode won't build a Catalyst app as a dependency of a Mac app (it builds the iOS variant and refuses
to embed it), so the helper is built on its own scheme first and a script phase copies it into
`Contents/Library/Helpers` before the app is signed. A Catalyst app needs a development certificate,
so `make app` and CI build the helper unsigned (`HOME_SIGNING=NO`) and the script signs it ad-hoc
without HomeKit. Needledrop checks the helper's signature for the HomeKit entitlement and says to
use `make run-signed` instead of launching a helper that can't work.

## Recommendations for the open questions

**SwiftData vs GRDB → GRDB.** The library is relational (album ← tracks ← recordings ← plays),
needs dedup queries ("best recording of this pressing"), and is written from actors off the
main thread. SwiftData's `ModelContext` isolation and migrations get in the way there. GRDB gives
SQL, observation for the library wall, and predictable migrations. It's the only third-party
dependency this needs.

**Depth for living cover → Core ML Depth Anything V2 Small**, run once per album and cached as
a 16-bit PNG. Vision has no general monocular depth request for flat artwork. It's a one-off cost
of a few hundred ms on Apple silicon.

**Low-res output → render at a fixed 640×480 (or 720×480) offscreen and scale up with a soft filter.**
Composite can't show more detail than that anyway, and rendering at that size lets you design for
exactly what reaches the TV and keeps fps headroom. Add a slight blur/bloom pass before output so
edges don't shimmer. Make the internal resolution a setting so an HDMI TV later can use native resolution.

**33⅓ vs 45 → compare how fast `matchOffset` advances against wall clock across re-matches.**
Shazam matches the audio content, so the ratio of offset change to elapsed time ≈ 1.0 at the right
speed. Playing a 45 at 33⅓ gives ≈ 0.74 (and the match usually fails). Lock in the RPM after
two re-matches agree; use the manual override when there are no matches.

**Lyrics → Metal.** Kinetic type that swells with RMS, smears and blends with the scene has to
composite inside the renderer. Rasterise glyph atlases with Core Text (or SDF for big sizes) and
animate them in shaders. A SwiftUI overlay would mean two compositors and no shader effects on the text.

## AirPlay speaker groups for the pass-through

**The pass-through can play to several AirPlay 2 speakers at once, via a private API.**
macOS gives apps no public way to send live audio to more than one AirPlay speaker. The
Core Audio AirPlay device takes one receiver at a time, and Control Center can't group them
for system audio. AVPlayer can group speakers through the public route picker, but it needs
an asset: a live turntable would have to go through a local HLS stream, adding seconds of
latency. So `AirPlayRoute` does what Music does, following the MIT-licensed
[Airlift](https://github.com/jgarms/airlift): an `AVSampleBufferAudioRenderer` is attached
to the private audio `AVOutputContext`, and the system `AVRoutePickerView` is pointed at that
context (`setOutputContextID:`), which makes its list multi-select. airplayd owns the group
and keeps the speakers in sync. It adds about 2 s, as AirPlay to one speaker does, so the
Output latency setting still lines the picture up. Every private call is looked up at
runtime; if one is missing, the pass-through falls back to the Mac's output.

Limits: speakers can only be chosen in the system picker (listing or selecting them from
code needs an Apple-only entitlement), so there is no "all" switch, just tick them all;
and macOS forgets the choice when the app quits (each launch gets a new context).
