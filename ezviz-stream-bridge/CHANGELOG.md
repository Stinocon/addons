# Changelog

## 0.5.10

- The H.264 PPS validator now reads the whole set -- se(v) tail, extension block and
  scaling matrices, the way the specification spells them -- instead of a prefix.
  Verified against 35 real encoder outputs (including high10, 4:4:4 and
  custom-quant-matrix streams, all accepted); the rate at which a scrambled body
  passes as a PPS drops from ~33% to ~1.6%. `level_idc` is read but no longer
  checked: decoders ignore the byte and real encoders emit levels the annex never
  assigned, so checking it refused legal streams.
- The session-token file now has an interprocess lock: the supervisor and the
  telemetry push worker both write it, and a renewal is stored only while the file
  still holds the session it renews, so the two can no longer clobber each other's
  newer session. Credential files read back with loose permissions draw a warning,
  and the digests of refused elevation codes are HMAC-keyed with a per-install key
  file (both the guard file and the key are now excluded from backups).
- The proxy answers slowloris with a request-head watchdog and a 64-connection cap,
  and a stream request that arrives during the wake cooldown gets `503` with
  `Retry-After` instead of a `200` that delivers no byte for minutes.
- New `allow_custom_region` option: a `region` outside `*.ezvizlife.com` is refused
  at start-up unless it is on, instead of failing later at login as if the password
  were wrong. CI workflow actions are pinned by commit SHA. Assorted locking fixes
  in the stream hub, LAN session and supervisor (one shared token check per
  reconcile pass), and the decryptor drops orphan NAL bytes rather than re-emitting
  them out of order.

## 0.5.9

- `POST /reboot` now requires the shared secret the new `reboot_token` option holds,
  sent as the `X-Reboot-Token` header; unset, the endpoint answers 403 to every
  request. The stream itself stays unauthenticated, but a reboot is a state-changing
  action on a physical device and a header-less POST is a CORS simple request any web
  page visited on the LAN could drive. The token travels to the proxy as an owner-only
  file, never on the command line, and is excluded from backups.
- New `mqtt_tls` option wraps the broker connection in TLS (system CAs); the bridge
  warns at start-up when a non-loopback `mqtt_host` is combined with credentials and
  no TLS. Off by default: the documented deployment is the Mosquitto add-on on the
  same host.
- The supervisor health-checks each running proxy (`GET /status` on the loopback every
  60 s); three consecutive failures restart a proxy that is alive but wedged, instead
  of leaving the camera dark while the log says "proxy up".
- Hardening from a full audit: H.264 parameter sets are validated structurally in every
  path that caches or serves them (the header-only check false-passed encrypted bodies
  ~6% of the time and poisoned the persisted cache); RTP reassembly checks sequence,
  timestamp and SSRC continuity; a refused set no longer escalates to "your key is
  wrong" and a dead stream; encrypted H.264 program-stream cameras are recognised as
  encrypted; credential fields stay out of log reprs; the parameter cache is written
  owner-only and atomically with a format version, so caches written before the
  hardening are discarded once; `Connection: close` is actually honored.


## 0.5.8

- The startup log no longer calls a persisted (warm) parameter-set cache cold, and the
  cached-prelude line names the codec it actually prepends instead of saying HEVC for an
  H.264 camera. Log wording only.

## 0.5.7

- The parameter-set cache file is shared by the one proxy process per camera: a write now
  merges that camera's entry into the file (read, lay this process's new entries over it,
  replace atomically) instead of rewriting it from its own memory, so a camera's new sets
  no longer erase or roll back another camera's entry.
- An MPEG-PS join the session cannot wait for — an encrypted stream, or one whose stored
  key was refused, whose sets read only through the decryptor mid-stream — keeps the 25 s
  FFmpeg probe window that 0.5.6 shortened to 5 s for the other MPEG-PS joins.

## 0.5.6

- An MPEG-PS stream's probe is back to 5 s: with the video's parameter sets in hand FFmpeg
  still ran its whole 25 s analyzeduration (measured 21.6 s after a prelude that already
  carried them, 28.2 s from the consumer's connect — 1.8 s inside go2rtc's 30 s). The
  sets the session's own wait finds are now written at the head as a prelude too; MPEG-TS
  keeps the 25 s window.

## 0.5.5

- An MPEG-PS stream is now served video-only (`-an`): the audio track inside the container
  is what FFmpeg could not resolve (a CPD5 doorbell's reads as mp2, `Header missing`), and
  an audio stream without codec parameters kept the probe running to its 25.45 s limit
  before the muxer failed the whole remux. RTP audio (a second input) is unchanged.

## 0.5.4

- A camera whose stream carries no usable parameter sets no longer keeps the camera awake:
  that session ending arms the same growing cooldown as a camera timeout (`no parameter
  sets` in the close line) instead of being retried the instant the consumer reconnects. A
  CPD5 doorbell ran 221 sessions in 7 h and served 2.
- A mid-GOP MPEG-PS join now waits for the camera's next keyframe itself — up to 30 s, past
  the 25.45 s at which FFmpeg's probe used to give up — and hands FFmpeg the buffered stream
  once the sets are in it; a stream that never carries them ends with an explicit error
  naming the packet count. H.264 parameter sets inside MPEG-PS are read and cached too, and
  the cache is written to disk (beside the token) so a restart no longer loses the sets a
  session had learned.
- With `prefer_lan`, the whole LAN phase shares one 3.5 s budget instead of handing each
  candidate the full `first_video_timeout`: three serial attempts plus the command port used
  to put the cloud fallback 29–35 s after the consumer connected, past go2rtc's 30 s.
- The command-port attempt logs its endpoint and which credential it logs in with: the
  camera's `verification_code` from the options when one is set, the stored media key
  otherwise. If a command-port login is refused, set `verification_code`.

## 0.5.3

- An RTP join with no parameter set in its first eight packets no longer hands the stream to
  FFmpeg's `mpeg` demuxer, which cannot read RTP and left the HTTP response at zero bytes. The
  session reads on for up to ten seconds for the sets the camera's next keyframe carries, and
  opens on the parameter sets the VTM handshake carried when the cache is cold. A stream that
  still yields no codec ends with an explicit error naming the packet count, so the consumer
  can reconnect with a fresh session.

## 0.5.2

- A reboot can name one of the kit's own serials. The account names a doorbell kit as one
  hyphenated pair, and a reboot the pair acknowledges without the device moving is the
  known failure: `POST /reboot?serial=<half>` asks for the camera's or the chime's own
  serial instead, refused for any serial this camera does not own.

## 0.5.1

- `POST /reboot` on the stream's own port asks the cloud to restart the camera. The one
  deliberate mutation on that port, logged like any other connection, for the camera whose
  stream has gone dry and may need exactly that restart -- the bridge's own log is where
  the effect belongs, a minute later, when the camera's first LAN attempt meets it fresh.

## 0.5.0

- A camera's second LAN dialect is tried before the cloud fallback: the port-8000
  HCNetSDK preview. The CAS local-SDK stream is the app's first LAN choice, and a
  camera that opens its transport and never speaks -- measured on a CPD5 doorphone,
  which the cloud CAS accepts by its own device serial and which answers the local
  TCP session with silence -- is now tried on the Hikvision command port, logged in
  with the camera's stored verification code and running the app-observed live-view
  plan, whose last step asks the camera for an I-frame. The attempt needs
  `prefer_lan` and a stored key (present wherever `decrypt_encrypted_video` fetched
  one), names itself in the log, and a camera that refuses it reaches the cloud
  fallback exactly as before.

## 0.4.2

- Every refused LAN attempt says where it died. The refusal of the first serial
  named only the last error by the time the fallback served, which hid the one
  attempt that mattered -- a kit whose camera-half was accepted by the cloud and
  then produced nothing on the wire. Each attempt now logs its own ending and
  the transport's own account of what it tried, so the log answers "did the cloud
  refuse, did the camera refuse, or did nothing answer" without another release.

## 0.4.1

- A doorbell kit's LAN credentials are asked for by the kit's own device serials. The
  kit pairs camera and chime under one hyphenated serial, and the account names the
  pair that way, but the CAS platform hands a device's stream credentials to the
  device's own serial: the first LAN attempt under the kit's streaming serial was
  refused by the cloud with nothing in the response naming why. A refusal before
  anything was served now retries the kit's halves in order, each named in the log,
  and only a camera whose every serial is refused falls back to the cloud stream.

## 0.4.0

- A camera can be served from its own LAN stream. The cloud session joins a stream the
  camera is already sending, and a camera that never repeats its parameter sets in-band
  serves a mid-GOP join nothing at all -- the CPD5 doorphone that motivated this never
  sent one readable set in twenty-five seconds of packets, and its handshake's stream
  head turned out to be a forty-byte Hikvision structure with no sets in it either. The
  camera's own SDK stream is the other way in: requested from the camera itself, it
  starts with a keyframe, because there was nothing before it. Per camera, the new
  `prefer_lan` option (off by default) serves that stream, opened on the camera's LAN
  address with the transport pyezvizapi selects and remuxed like any other; the cloud
  session remains the fallback, served the moment the LAN stream cannot be established,
  with a line that says why. A camera with Video Encryption on keeps the cloud stream,
  and a camera whose LAN stream speaks the ECDH transport is served by the fallback and
  a line says so. The on-demand rule is unchanged: no consumer, no stream.

## 0.3.8

- A stream head that is not Annex-B is read too: the units inside it are scanned for. The head
  measured on the CPD5 doorphone is forty bytes that start with the IMKH magic, declare no
  offsets, and carry the codec's parameter sets at a position nothing in the structure names
  -- which is to say, the 0.3.7 reader found nothing in the head it was handed. A byte that
  reads as an H.264 SPS header naming a real profile, followed by one that reads as a PPS, is
  where the sets start: the SPS runs to the PPS, the PPS to the end of the head. A head that
  still does not read is logged with its own bytes (up to 256 of them), because the head is the
  diagnostic ground and twenty-four bytes of it were not enough to tell anyone anything.

## 0.3.7

- A mid-GOP MPEG-PS join opens on the stream head the VTM handshake carried.
  The StreamInfoRsp the cloud answers a session's start with has a `streamhead`
  field -- the codec header the camera's stream opened with, out of band -- and
  some cameras never repeat their parameter sets in-band at all: measured on a
  CPD5 doorphone, twenty-five seconds of packets without one readable set, with
  FFmpeg dying on `dimensions not set` while the stream itself was healthy. The
  head is base64-decoded, validated to the same bar as every parameter set the
  bridge hands a decoder (H.264 SPS/PPS, HEVC VPS/SPS/PPS), and a join that gets
  no sets of its own opens on it. What the handshake carried is logged, because
  the head is also the diagnostic ground when a stream still does not serve.
- H.264 parameter sets now work everywhere the HEVC ones already did: the PS
  prelude and its `ParameterSets` are codec-aware, and a join whose prefix shows
  no pack header still gets one, from a default the parser accepts.

## 0.3.6

- FFmpeg's probe of an `mpeg`/`mpegts` input is stretched to 25 s and 64 MiB.
  Its own defaults gave up after about five MiB of unread stream, and a session
  that joins a stream mid-GOP holds its parameter sets until the camera's next
  keyframe: a camera whose keyframe interval outlasts the defaults then died
  as a remux failure (`dimensions not set`, nothing served) while the stream
  itself was healthy. A join that catches its keyframe within the window is
  served from it, still inside the thirty seconds go2rtc gives a source that
  has produced nothing. A stream that opens with its parameter sets is
  unaffected: the probe still ends as early as it did.

## 0.3.5

- The HTTP ports no longer park a thread per silent connection. A client
  that connects and never sends its request line used to block a handler
  thread and a socket forever -- invisible in the connection log, because
  the lines the log consists of never ran -- and on a mapped port that is
  an unauthenticated exhaustion vector the log cannot even see. Every
  connection now has 30 seconds to say something.
- Client headers are logged through an allowlist, and every client-supplied
  value is flattened to one line. A folded User-Agent survives the stdlib's
  parser with its CRLF embedded, so a client could inject fake log lines --
  fake timestamps, severities, events -- into the one artifact users are
  asked to paste; a credential in a custom header was printed verbatim at
  debug. The few headers that say something about the consumer are shown
  flattened; everything else is named and redacted.
- SIGTERM now stops the proxy the way a rejected session always did. The
  default disposition killed the process where it stood: no close lines, no
  drain, and the supervisor's 10-second grace never engaged. The signal
  ends serving cleanly, in-flight streams log how they closed, and late
  subscribers are refused (503) instead of opening a session nothing will
  ever end.
- An encrypted RTP stream with no key configured says so, and stops
  poisoning the parameter-set cache. Some encrypted cameras stream their
  content over the plain STREAM channel, so the packet-level refusal never
  fired; the session served ciphertext as `hevc` in silence and cached the
  unreadable sets for every later join. The MPEG-PS path already named Video
  Encryption in exactly this case; the RTP path now keeps the same promise.
- A mid-GOP join carrying one HEVC filler-data NAL no longer reads as a
  wrong media key. The claim check's H.264 reading accepted byte0 alone, and
  0x48 -- a filler NAL (type 36) -- collides with a bare H.264 PPS, refusing
  the join with a verdict that named the wrong problem. H.264 claims only
  an SPS-shaped unit now; the codec detection itself refuses a bare PPS for
  exactly this collision.
- The encrypted-prefix payload-type fallback can no longer name the audio.
  An AU header section reads as a whole unit under any codec, so when every
  parameter set was fragmented across bodies the audio's payload type won
  the fallback -- and a later join built on it skipped every video packet.
  Audio bodies are excluded from the fallback's evidence, and the exclusion
  is checked against the RTP payload rather than the whole VTM packet.
- Cached parameter sets must be complete, on both the clear and the
  encrypted path. A prefix that cuts a PPS mid-fragment used to cache a
  prelude without it, and every join read `PPS id out of range` until the
  camera's next keyframe -- the noise the MPEG-PS path's completeness check
  exists to prevent.
- A payload classified as MPEG-TS is demuxed as one. The classifier pays
  for the stronger evidence -- a 0x47 grid three sync bytes deep -- and the
  plan threw it away, serving a transport stream to the MPEG-PS demuxer,
  which cannot read it.
- The video pipe's close can no longer race its drain into a recycled file
  descriptor. `_VideoPipe` was the one writer without `_AudioPipe`'s
  lock-and-flag discipline, and the teardown of a wedged pump released the
  descriptor while the pipe's own flag still said open.
- A camera removed from the options no longer haunts Home Assistant. Its
  discovery configs are retained on the broker and its availability is
  retained online from the previous run; the first start after the removal
  now retires everything the bridge ever discovered for that serial and
  marks it offline. The published serials are remembered beside the session
  token.
- One failed account poll no longer flips every camera offline at once.
  The old behaviour made any `to: unavailable` automation flap on every
  cloud hiccup; a blip now keeps every camera's last state, and only three
  failed passes in a row mark them offline until a pass succeeds -- the
  outage signal a push-less configuration would otherwise not have.
- Motion ON is published by the loop's thread, one pass (a second) after
  the push. The push thread publishing it directly raced the state publish
  that had snapshotted motion a moment earlier, and a stale OFF could land
  after a fresh ON.
- A `media_key_code` the cloud already refused is not retried before the
  day is out. A wrong or stale code left in the options re-asked the cloud
  on every restart, and each refusal may cost the owner another email; the
  guard now remembers every code it refused (hashed, up to three), so
  alternating between two wrong ones buys nothing either.
- `mqtt_discovery_prefix` is validated at load, and at the telemetry's
  command line too: a prefix with a space or a wildcard produces discovery
  topics Home Assistant's discovery never matches, which reads as "telemetry
  broken" rather than "prefix typo'd".
- A damaged MQTT credentials file exits with one line instead of a
  traceback, and a cloud answer that is not a device page is treated as a
  failed poll rather than a crash or a blanket offline.

## 0.3.4

- The wrong-key verdict no longer hangs on the encrypted-channel flag. Some
  encrypted cameras stream their content on the plain STREAM channel (a C6N,
  measured), so the channel flag is False there and the 0.3.3 message stayed
  silent for exactly the camera that motivated it. The parameter-set shapes
  alone decide: a prefix whose units claim to be parameter sets and read
  neither clear nor under the stored key means the key, whatever the channel;
  a prefix of slices is still a join, served on the cached sets as before.

## 0.3.3

- A doorbell kit's serial is accepted as the account returns it. A paired chime and
  camera share one hyphenated serial (`BK2099082-BK2096757`), and the option
  validation rejected the hyphen — the camera could not be configured at all,
  while the add-on's own account listing printed that same serial as the one to
  paste. The field now takes letters, digits and the hyphen, and still requires
  a digit, which is what keeps the six-letter verification code out.
- Every camera is its own MQTT device. The discovery payloads carried one
  bridge-wide identifier alongside the serial, and Home Assistant merges devices
  on any matching identifier — so every configured camera folded into a single
  device, its name, model and entity list whichever camera the registry happened
  to process first. The camera's serial is now the only identifier. Existing
  installs: delete the merged device once; the next poll re-discovers each
  camera on a device of its own.
- An encrypted H.264 stream whose key does not work says so. An encrypted SPS
  cannot name its codec (its profile byte is body, and encrypted), so when the
  stored key failed to make it read the session fell through to the `mpeg`
  demuxer in silence and the log read as "no parameter sets in the first
  packets" — advice pointed at the wrong problem. The key's refusal is now final
  and the log names the fix: the camera's verification_code, whose key skips
  the stale cloud copy. A prefix of slices — a mid-GOP join opening on the sets
  an earlier session cached — is served exactly as before.

## 0.3.2

- The bridge no longer wedges on a wrong media key. The walk that proves an
  encrypted RTP stream's key skipped its own advance when a parameter set did
  not read, so the exact case the walk exists for -- a stale or wrong key --
  spun one core at 100% until the add-on was restarted; the advance now comes
  first and the refusal is final.
- Camera-side endings now arm the wake-up cooldown. A stream the camera ends
  itself -- a clean close at a packet boundary, a TCP reset -- was classified
  as a cloud error and the consumer's reconnect loop knocked on the sleeping
  camera again with no pause; both now count as camera timeouts, and so do the
  permanent failures no retry can fix (an FFmpeg that will not launch, an
  encrypted stream with no key configured), which previously re-woke the
  camera on every attempt forever.
- The motion poll defaults to 30 s, scheduled from each pass's own start.
  `Motion_Trigger` is only true inside the alarm's sixty-second window, and a
  poll at exactly sixty missed every alarm its own latency pushed past the
  window. Existing installs keep their configured interval; only a fresh
  options file starts at 30.
- The alarm sound mode select offers only SOFT, INTENSE and SILENT -- the three
  the cloud's own endpoint accepts. CUSTOM and PLAN were refused by the cloud
  on every command.
- Commands from Home Assistant coalesce and apply one per loop pass: a select
  toggled twice asks the cloud once, and a burst can no longer stall the
  motion expiry behind a queue of cloud round-trips.
- One camera's failed status fetch no longer marks every camera offline, and
  the "not on this account" warning fires once per serial instead of every
  poll. A refused MQTT connection says why instead of retrying silently
  forever, and a broker that rejects the credentials ends the process for the
  supervisor's restart policy.
- Credential stores are harder to lose: a token, media-key or guard file that
  is not valid UTF-8 is recovered from instead of bricking the start-up loop;
  token writes are fsynced before the atomic rename; the media-key guard is
  restored to its pre-request state when a request dies on the network instead
  of arming a day-long wait for an email that was never sent; a verification
  code in the options that starts with a zero travels intact instead of being
  refused as a different number.
- The per-camera media keys, the guard and the MQTT credentials live beside the
  token file -- wherever it was put, not only /data -- so the documented
  non-add-on deployment works too; a login the account rejects stops the
  add-on instead of spending one more login per camera on it; the MQTT
  credentials file is removed when its options are cleared; FFmpeg's stdin is
  closed exactly once (a recycled descriptor could be closed out from under an
  unrelated connection); the decryptor's held partial block is bounded and its
  end-of-stream flush returns bytes in stream order.

## 0.3.1

- The push channel is now a sensor instead of a log line. One bridge-level
  diagnostic entity -- `sensor.ezviz_bridge_push`, its id declared in the
  discovery payload so it is exactly that and not something HA composes --
  publishes the push's health in one stable word per transition: `connected`,
  `down` (the worker is negotiating or retrying, which a start-up and every cut
  are), `off` (no push -- the token has not migrated to the channel-99 profile),
  `failed` (the process is exiting because of the push: a fatal worker, a dead
  session, or a channel that never connected past the grace window -- so a
  restart loop reads as `failed`, not as an unchanged `down`). The migration's
  sequence is `off` → `down` → `connected`: an automation triggers on
  `to: "connected"`. The state is published on change and re-asserted after a
  broker reconnect (a publish during a connection gap is lost without an
  error), and the discovery rides every poll like the cameras' own, so a broker
  restart or a wiped retained store heals on the next pass instead of leaving
  the sensor silently absent.
- Note on the entity id: it is declared (`default_entity_id`), and HA applies
  that declaration only when it creates the entity. If an earlier build ever
  created the composed `sensor.ezviz_stream_bridge_push_channel` on your
  broker, delete that entity once and it comes back as
  `sensor.ezviz_bridge_push`.

## 0.3.0

- pyezvizapi 2.9.1, and with it the push that library actually maintains. The 1.0.5 push
  registration was a legacy the 2.x line refuses outright ("Legacy push registration is no
  longer supported"), so the telemetry now drives the channel-99 worker: it owns the
  connection and reconnects by itself, and the loop watches its diagnostics instead of
  re-registering -- restarting the process only for a worker gone fatal, a session the
  cloud stopped accepting (which the worker would retry every 30 s, forever and silently),
  or a channel that never reaches connected again. A token that has not migrated yet means
  running without push, not dying over it: the poll carries the motion, the log says so,
  and the next login migrates. The login migrates the account to the channel-99 profile
  best-effort -- if the migration wants its own verification code or the account refuses
  it, the plain token is stored (never the half-migrated one the failed migration leaves
  in the client), video and the motion poll are unaffected, and the next login retries.
  The motion poll stays the primary source either way (Finding 13: the push channel has
  never delivered on this account).
- The installation identity (`feature_code`) is now part of the stored token and rides
  along to every client and login. pyezvizapi 2.x validates it at every client
  construction, and its default is this host's MAC -- new every process here, new every
  container recreation in the add-on -- so without this a channel-99 token would be
  rejected after every container recreation, and EZVIZ would count a fresh terminal per
  login.
- Login failures are classified by the reason the 2.x API carries instead of the sentence
  it prints: a locked account (code 1400) and a CAPTCHA challenge (1015) now stop the
  add-on with a message naming what to fix, where 1.0.5's word matching read them as
  retryable and hammered the login. The two reasons the 2.x table itself marks as
  retryable -- a stale login key, a verification rate limit -- are retried on the
  supervisor's capped backoff instead of stopping. A refused verification code is told
  apart from a missing one by its reason, and gets the way out that fits it.
- The video path is untouched: the stream modules were renamed upstream, the signatures
  the session drives (`open_cloud_stream`, `VtmStreamClient.iter_packets`, the VTM
  channels) are identical, and the session code did not change.

## 0.2.15

- The alarm picture is not exposed at all, on purpose. 0.2.14 replaced its sensor (whose
  300-plus-character signed URL could never fit in a Home Assistant state, which capped it at
  255 and logged two warnings per poll) with an image entity -- and live data settled what
  the first design assumed away: the cloud serves every alarm picture Hik-encrypted
  (`hikencodepicture`, opened only by the device's verification code) with an
  `application/octet-stream` content type that no Home Assistant entity renders, so the image
  sat empty and logged errors per alarm. The picture is not decryptable without a credential
  only the device owner has, and neither a permanently broken sensor nor a permanently empty
  image beats an absent entity; the alarm's type, name and time sensors remain. The startup
  cleanup now clears both retired discovery configs from the broker: the sensor every version
  up to 0.2.13 published and the image 0.2.14 did.

## 0.2.14

- The last alarm picture works, and the error log gets its breath back. The cloud hands out the
  picture as a signed URL of 300+ characters; a sensor state stops at Home Assistant's
  255-character limit, so the entity sat on "unknown" and every 30-second poll logged two
  warnings about it (~5,700 lines a day). The picture is now discovered as an image entity --
  the URL is a pointer the image fetches itself, never a state -- and since the URL is
  re-signed on every read (always "changed", never meaningfully), it is published only when the
  alarm it belongs to is new, not on every poll. The retired sensor's discovery config is
  cleared from the broker at startup with an empty retained payload; without that, a retained
  config nobody owns anymore would keep the broken sensor alive in Home Assistant.

## 0.2.13

- Fixed a leak on the hot path: every consumer disconnect -- the normal go2rtc/Frigate
  reconnect cycle -- left the stream handler spinning on an unfinished subscription, holding its
  thread and socket forever. Unsubscribing now finishes the discarded subscription, so the
  handler reads its end and exits. Also: the telemetry's first poll now ends the process with
  the fresh-login exit code on a rejected session (it used to crash generically); an alarm
  older than a shortened `motion_off_delay` is no longer armed as fresh by the poll; and the
  MQTT credentials file is written owner-only and atomically, like the token and media keys
  always were. Documentation corrected with it: Finding 13 now records that the push channel
  has never delivered on this account in any state tried (the early "fresh registration
  delivered" reading was the restart loop's startup poll), and the READMEs no longer describe
  the push as the motion source.

## 0.2.12

- Motion that actually arrives. The push channel has not delivered a single alarm on this
  account (0.2.11 kept re-registering it every cut -- the rhythm is healthy, the deliveries
  are not), so the motion entity was silently dead. The status poll now carries the motion
  too: the status already contains `Motion_Trigger`, the same sixty-second-fresh signal the
  official integration's sensor ran on for years. The window opens anchored to the alarm's
  own time (`Seconds_Last_Trigger`), expires on the same clock the push path uses, and a
  push still arms it first whenever the channel does deliver. The default
  `telemetry_poll_interval` drops from 300 to 60: the signal is only true for sixty seconds
  after an alarm, so anything slower misses most alarms outright. 30 gives the latency the
  official sensor had, for one more cloud call a minute.

## 0.2.11

- Kept the push connection alive through the server's once-a-minute cuts. The 0.2.10 fix
  rode out every cut on the client's own reconnect; the telemetry now re-registers at every
  cut instead -- stop, register, connect, about once a minute -- keeping the session in the
  state the server would serve (the channel has not delivered on this account in any state
  tried; the measured account is in the main repository's investigation, Finding 13, which
  0.2.12 corrected in full). A drop that survives two minutes of failed re-registrations
  still restarts the process, and a rejected session still ends it for a fresh login.

## 0.2.10

- Fixed the telemetry restarting every minute. The EZVIZ push server closes the connection
  about once a minute and the client reconnects on its own. The telemetry's health check
  mistook that rhythm for a dead
  connection, restarted the process every minute, and every restart deregistered the push on
  the way out. A drop now only restarts the telemetry when it has stayed down for two
  minutes; a drop the reconnect fixes is logged once and ridden out.

## 0.2.9

- New MQTT telemetry, off until `mqtt_host` is set. Point it at the Mosquitto add-on and every
  configured camera appears in Home Assistant by itself, as one device: motion, battery, the
  light/sound/infrared/sleep/privacy switches the camera actually has, the alarm sound mode,
  the last alarm, the IPs, the firmware. The bridge publishes the discovery, so there is no
  YAML to write -- and no reason to keep the official EZVIZ integration around for its
  entities (its camera entity and PTZ buttons excepted).
- Motion arrives over the EZVIZ push connection, in real time, and stays on for `motion_off_delay`
  seconds after the last alarm (60 by default: the same window the official integration's sensor
  uses, which door automations are already timed against). A status poll every
  `telemetry_poll_interval` seconds keeps the rest current. The poll reads the cloud, not the
  camera, so it never wakes a battery device.
- Commands travel the same road back: Home Assistant publishes to the command topic, the bridge
  calls the cloud API, then republishes what the camera actually reports. A command the camera
  refused shows up as the state it already had, and the toggle snaps back to the truth.
- The telemetry is its own supervised process, with the same restart policy as the video proxies:
  if it dies, the streams keep flowing and it comes back on a capped backoff.
- Stated up front, again: the alarms and the status come from the EZVIZ cloud, because these
  cameras have nothing else to talk to (the investigation in the main repository is the measured
  account). The broker is yours; the data source is not.

## 0.2.8

- Fixed two decryption faults that hit an encrypted stream now and then: a packet boundary
  landing inside a NAL's opening left that NAL encrypted (a corrupted frame every few
  minutes), and a body whose last block ends in a zero stayed encrypted at the end of a
  buffer, which occasionally read as a wrong verification code.
- Stopped spending logins where they cannot help: a wrong password or a locked account now
  stops the add-on with a clear message instead of retrying, and the camera-listing hint no
  longer logs in for configuration errors that have nothing to do with the cameras.
- Privacy: the cameras' media keys are kept out of Home Assistant backups, like the session
  token already was; a mistyped `mfa_code`, the account's email address and a consumer's
  own `Authorization`/`Cookie` headers no longer appear in the log.
- Reliability and speed at start-up: cloud sessions are closed after use, a token verified
  moments ago is not verified again for the next camera, and a port left empty in the UI
  falls back to its default instead of failing.
- The README's two-factor and cooldown sections now match what the add-on actually does.

## 0.2.7

- New optional `mfa_code` field, for accounts protected by two-step verification. When the EZVIZ
  account asks for a code at login, the app emails one to the account owner: put it in the field,
  restart, and clear it once the login has succeeded. Accounts without two-step verification keep
  working exactly as before, and the field stays empty.

## 0.2.6

- Comments cleanup behind the key store. No behavior change.

## 0.2.5

- Fixed the most stubborn case of "the code is right but the stream stays encrypted":
  the keyframe arrives in a PES much larger than the bytes the bridge inspects before
  choosing, so the last parameter set never found its end inside them and a correct
  verification code was refused. The inspection now closes what it has read, and the
  sets are recognized where they lie.

## 0.2.4

- Fixed a walk bug that could stop a correct verification code from decrypting the
  stream: a packet without a length and the audio inside it could raise a phantom
  video packet, whose bounds ended in the middle of the encrypted parameter sets.
  The phantom is no longer raised, and a payload that cannot be a NAL's is left
  untouched. The wrong-key warning now reports what the first trial actually saw.


## 0.2.3

- When the media key does not decrypt the stream, the warning now also says what the
  decrypted bytes looked like to the trial itself — which check failed and the bytes
  around the camera's parameter sets. A wrong key and a stream the bridge reads
  differently than the camera writes it are no longer the same line in the log.


## 0.2.2

- The "media key is not this camera's" warning now says what actually fixes it: the
  camera's `verification_code`. Re-fetching the cloud's key returns the same stale copy,
  so the old advice sent you in a circle.


## 0.2.1

- New `verification_code` field per camera, for Video Encryption. The code printed on the
  camera — or the one the EZVIZ app shows for it — is the decryption key itself, so the
  cloud is never asked for a key and no verification email can trigger. Use this if the
  cloud-fetched key does not decrypt the stream: the cloud's copy can be stale.
- The add-on pins the bridge commit that implements this release.


## 0.2.0

- **Cameras with Video Encryption on are now served decrypted.** Turn on the new
  `decrypt_encrypted_video` option and the bridge fetches the camera's media key from
  the EZVIZ cloud and decrypts the stream itself. If the cloud asks for a verification
  code before releasing the key, EZVIZ emails one to the account owner: put it in the
  new `media_key_code` option and restart. A refused key is not asked for again for a
  day, and a failed fetch never keeps the add-on from starting.
- Battery: a wake-up that delivers nothing -- a camera that never woke, or fell offline
  mid-stream -- now holds the next one back for a pause that doubles on each failure,
  capped at five minutes. The first frame that does arrive resets it.
- `/status` also reports how many sessions were opened and how the wake-ups are doing.
- The add-on pins the bridge commit that implements this release.


## 0.1.21

- Each `GET /status` on the stream's port is now logged like a stream connection, so probing
  the port leaves a trace in the add-on log instead of silently answering. `/status` and the
  reserved `--path` are documented in the source README.
- The add-on pins the bridge commit that implements this release.


## 0.1.20

- The EZVIZ token file is now created owner-only from the first byte, instead of being
  chmod'ed a moment after it is written, and a failed write no longer leaves a partial file
  behind.
- A consumer that connects while the camera's shared session is already closing now waits for
  the next session instead of joining the dying one.
- The proxy serves a small JSON status at `/status` on its port (active consumers, open
  sessions, uptime), and both commands accept `--version`.
- An unknown `log_level` now logs a warning and falls back to `info` instead of doing so
  silently.
- The proxy log says once at start-up that the parameter-set cache starts cold, so a mid-GOP
  join right after a restart may show no video until a session opens the stream.
- Fixes: a spurious socket timeout in the disconnect watcher no longer reads as a client
  hang-up, and the audio-pipe byte counter no longer rescans its queue on every drop.
- The add-on pins the bridge commit that implements this release.

## 0.1.19

- Concurrent stream consumers for the same camera now share one EZVIZ cloud session and FFmpeg
  remux. A late consumer receives a bounded rolling MPEG-TS tail and joins the live output; a
  slow consumer is disconnected when its private buffer fills, so it cannot stall other clients.
  The upstream ends when the last consumer leaves.
- Added optional `max_stream_duration`, disabled by default. When set, it closes every consumer
  at that upstream age; clients that reconnect open a new shared session.
- The add-on pins the bridge commit that implements this release.

## 0.1.18

- **A camera no longer goes dark when the EZVIZ session expires.** Each camera's proxy holds the
  session token and renews it with EZVIZ as it goes; when EZVIZ refused that renewal, every
  stream of that camera failed until the add-on was restarted by hand. Now the proxy ends its
  streams (`reason='session expired'`), the bridge renews the session or logs in again, and the
  camera is back within seconds. A session renewed during the start-up check is also stored, so
  the cameras start on it instead of each renewing the old one.
- **Encrypted HEVC streams are recognised instead of cached.** A camera with *Video Encryption*
  on keeps the headers of its parameter sets and encrypts the rest, so 0.1.17 cached them and
  handed them to every later connection, where FFmpeg refused them again (`VPS 6 does not
  exist`, `PPS id out of range`). The bridge now reads the fields a decoder checks, keeps only
  parameter sets that read, and when a camera sends none that do it says so once, naming the
  setting to turn off. Cameras with encryption off are unaffected.
- **Two new optional settings**, hidden until *Show unused optional configuration options* is
  on: `first_video_timeout` (how long a session waits for the camera's first video, 25 s by
  default) and `timeout_cooldown` (the pause after a camera timeout, 30 s by default). Left
  unset, nothing changes.
- **Every build of a version is the same build.** The image used to fetch the bridge's `main`
  branch when it was built, so rebuilding a version could ship different code. It now installs
  the exact bridge commit of the release, and the build fails if that commit does not carry the
  add-on's version. The build also no longer needs git or a call to the GitHub API.
- The port descriptions now say what the log and the README already did: map the camera's port
  and use the Home Assistant IP, from Frigate too.
- Internally, the bridge's streaming code is split into smaller modules, with no change in
  behaviour, and its tests now run on GitHub for every change.

## 0.1.17

- The parameter-set cache now covers the cameras that speak MPEG-PS instead of RTP, which is
  what several battery models send (the BC1C among them). The bridge reads the video PES
  packets of a stream that opens normally, keeps the last HEVC VPS/SPS/PPS it sees, and when
  a later connection joins mid-GOP with none it writes those sets in a PES of their own,
  timestamped, ahead of the camera's packets. The camera's stream itself is untouched, so the
  audio keeps arriving with the picture. A join against a cold cache keeps the old behaviour:
  the bridge cannot hand over parameter sets it has never received, so the first session after
  a restart must open a stream that carries them.

## 0.1.16

- The bridge's log now says its version in the first line, read from the installed
  package: a log that cannot name the build it came from invites a guess, and a wrong
  one sends the diagnosis of a report down the wrong path.

## 0.1.15

- Fixed the connections that stayed black: a camera keeps one encoder timeline across
  sessions, so a second connection joins the stream mid-GOP and receives slices only, with
  no H.264/HEVC parameter set of its own. Such a join opened FFmpeg's `mpeg` demuxer and
  produced nothing at all (`bytes=0`) until the client gave up. The session that opens the
  stream now leaves its parameter sets in a per-camera cache, and a join whose leading
  packets carry none is served from it: the stream opens as the codec it is, and the
  picture is clean from the next keyframe on.

## 0.1.14

- Fixed the muted audio on the RTP path: with two inputs FFmpeg does not drain the video
  while it waits for the audio, so the bridge's single pump parked writing a full stdin
  and the audio pipe went dry behind it -- a deadlock only the stall watchdog could
  break, by ending the audio (issue #1, audio for ~2s then silence). The video to FFmpeg
  now waits in a bounded non-blocking queue, like the audio already did; a stdin jammed
  past the bound drops the oldest chunks and says so instead of muting the session.
- The audio input keeps its demuxer's own clock (a frame per 1024 samples) placed by the
  arrival gap the session measures between its first audio packet and its first video
  one, instead of the read time: the queue makes reads bursty, and read-time stamps
  folded seconds of audio into one instant.

## 0.1.13

- **The audio input can no longer park the session.** FFmpeg opens its inputs in order and probes
  the video one before it opens the audio input at all, so a session that wrote its buffered audio
  first could park on a full audio pipe while FFmpeg waited for video that the same thread had not
  written yet, with no way out: closing that pipe does not wake a thread already inside `write`.
  The audio descriptor is now non-blocking, and what it will not take is held and offered again on
  every later packet. Reproduced with a long `audio_window` before the fix, and pinned by a test
  that parks without it.
- **Audio that never reaches FFmpeg is counted, and said out loud.** Past the buffer bound the
  oldest whole chunks are dropped, whole chunks because a loss has to be a gap in the sound and not
  a corrupted frame, and the session warns with the byte count instead of losing audio quietly. The
  stall behaviour is unchanged: five seconds of silence ends that input so the video keeps flowing.
- **The line for an unserved payload type now says when, not why.** It reports whether that payload
  started before or after the moment the session stopped looking, which is the fact that decides
  whether raising `audio_window` is the fix at all. The previous wording blamed the window for
  payloads that had arrived while it was open.

## 0.1.12

- **The channel count is read from the camera instead of assumed.** An AAC Access Unit opens with
  its element id, and a single channel element is one channel where a channel pair element is
  two — so a stereo camera is no longer framed with the family's mono default and muxed as a
  broken pair. The reading skips the Access Units that name no channel, which is what an
  encoder's primer frame is (measured on FFmpeg's own AAC encoder), and the session logs whether
  the count was read from the stream or fell back to the default.
- **The log carries the measured cadence.** The sample rate is the one part of the configuration
  no field in the payload holds, so it stays the family's 16 kHz — and the session now prints the
  interval between the packets it actually received beside the rate that interval implies, which
  is the only cross-check that assumption can have.
- **`--first-video-timeout` and `--timeout-cooldown` refuse `nan` and `inf`,** as `--audio-window`
  already did. Every comparison against them is false, so a no-video budget of `nan` never fires.
- **The stall recovery is covered by the gate.** It was measured on one ffmpeg and shipped with
  the measurement written down; a leg of `tools/verify_rtp_against_addon.sh` now paces a stream
  whose audio stops mid-session and asserts that video arrives after the input was given up, on
  the ffmpeg this image installs.

## 0.1.11

- **The audio watchdog could end the session it was there to save.** When the camera's audio had
  been quiet long enough for that input to be given up, a packet being written at that moment
  could take the whole session down with it — video included — instead of costing a frame. A
  microsecond race against a five-second threshold, and the fix is a bound reference, but the
  failure was exactly the one the guard exists to prevent.
- **`--audio-window` on the command line now refuses `nan` and `inf`.** The add-on options
  already did; the flag did not, and `nan` disarms every comparison it is used in, including the
  deadline it was meant to set.

## 0.1.10

- **A camera that sends its video as RTP now carries its sound too.** Not every device on this
  cloud relay sends MPEG-PS, and the ones that do not put their audio on the same RTP session as
  their video, under a second payload type: RFC 3640 `MPEG4-GENERIC` in `AAC-hbr` mode. Those
  payloads carry Access Units with no ADTS header — the header belongs in the camera's SDP, which
  this bridge never sees — so the session unwraps them, rebuilds the header from the standard
  `AudioSpecificConfig` of the family (AAC-LC, 16000 Hz, mono), and gives FFmpeg a second input
  for the result. An MPEG-PS session is untouched: it carries its own audio inside the container
  and waits for nothing. Verified end to end against the ffmpeg this image installs, for both
  video codecs, with the ADTS rebuilt from the camera's Access Units checked against the ADTS
  FFmpeg wrote in the first place, byte for byte.
- **Finding the audio costs a little latency, and one option controls it.** FFmpeg has to be told
  about that second input before it starts, because an input it opens and never receives a frame
  from blocks it for good — so a session reads its leading packets for up to `audio_window`
  seconds (2 by default) looking for the camera's audio. A camera whose audio starts with its
  video pays only until that first packet arrives; one that sends no audio at all pays the whole
  window, once per session. `audio_window: 0` turns the audio path off and serves video only.
- **An audio stream that stops does not take the video with it.** FFmpeg stops muxing altogether
  when one of its inputs has no data in it, so an audio input that has been silent for five
  seconds is ended: that session keeps the video and loses its sound, which is the better half of
  the trade. Every session that handles audio logs the config it assumed and how much of it was
  unreadable, so a camera that differs can be seen rather than heard.
- **A second payload type that turns out not to be audio now says when its media started.** The
  session records that time for every payload type against the window it was willing to wait for
  it, so a camera whose audio begins later than the window is corrected from a log line instead
  of guessed at again.
- Nothing about the forwarded stream changes for a camera that was already working. The video path
  is the same, an MPEG-PS session is byte for byte what it was, and the new lines appear only for
  a session that carries a second media payload type.

## 0.1.9

- **What a discarded RTP payload type carried is now reported, not only counted.** One RTP
  session can carry more than one payload type — a `CS-C8c` sends its metadata next to its video
  — and the count of the packets skipped says how much was discarded and nothing about what it
  was, because a second media stream and more of the camera's own metadata are the same number.
  A session that carried a second type now logs, per type, how many packets it saw, how many of
  them carried media at all, and the size range of those payloads. It is the difference between a
  stream that is mute because the camera sent nothing and one that is mute because part of what
  it sent was dropped on the floor.
- **With `log_ffmpeg_stderr: true`, the diagnosis names the codec.** The first bytes of each
  payload type's first media packet are printed, and the RTP header line now carries the SSRC:
  two payload types can share one synchronisation source and still number their packets
  separately, which is what a second sender on one RTP session looks like. Up to six payload
  types are printed, with a count of any beyond that.
- Nothing about the forwarded stream changes. The payload type the codec was named from is still
  the only one depacketized, an MPEG-PS session is untouched, and the new lines appear only for a
  session that carried a second payload type.

## 0.1.8

- **A camera that sends its video as RTP now works.** Not every device on this cloud relay sends
  MPEG-PS. A `CS-C8c` sends RTP carrying RFC 6184 H.264 — SPS, PPS and a fragmented IDR split
  across FU-A packets — and FFmpeg's `mpeg` demuxer produces nothing from it: `could not find
  codec parameters`, `bytes=0` in the connection log, on a stream that was arriving perfectly
  intact. Every session now reads its leading video packets, classifies the transport from them,
  and when the payload is RTP depacketizes it into an Annex-B elementary stream (single NAL
  units, STAP-A and AP aggregates, FU-A and FU fragments, RFC 6184 H.264 and RFC 7798 HEVC)
  before starting FFmpeg with the codec as its input format and `-use_wallclock_as_timestamps`,
  without which the MPEG-TS muxer refuses a stream whose container carries no timestamp.
  Verified end to end against the ffmpeg this image installs, for both codecs. An MPEG-PS
  stream — the case that already worked — is unchanged, byte for byte. The price is up to eight
  packets of added latency on every session, because the decision has to be made before FFmpeg
  exists.
- **A stream that produces nothing now says why.** A payload that is RTP with no H.264 or HEVC
  parameter set to name its codec is logged as such and left on the demuxer it has always used,
  rather than refused on a transport the bridge may simply have read wrong; and the packets the
  depacketizer could not read are counted and reported when the session ends. A bare `bytes=0`
  with nothing to act on was the failure this whole line of work started from.
- The `log_ffmpeg_stderr` diagnostic prints the same leading packets as in 0.1.7. Its transport
  line is now the reading the demuxer is chosen from, not only a diagnosis.

## 0.1.7

- **The diagnostic prints the leading packets, not just their first 24 bytes.** With
  `log_ffmpeg_stderr: true`, a payload whose transport is anything other than MPEG-PS (RTP,
  MPEG-TS or unknown) is now printed packet by packet for the first eight packets of the
  session — or all of them, if the session ends first: the length, the decoded RTP header
  fields, the leading 64 bytes, and the payload sliced out at the offset `pyezvizapi`'s own
  unwrap computes. The 24-byte head could not answer the question the flag exists to answer —
  where the video starts and which codec it is — because an RTP header alone is 12 bytes plus up
  to 60 bytes of CSRC list plus a variable-length extension: a camera reported as `transport=RTP`
  with the extension bit set puts its media 40 bytes past the end of what the line printed.
- An MPEG-PS stream, the working case, is unchanged: no packet dump, no retained bytes, and
  nothing different is written to FFmpeg. The flag stays off by default.

## 0.1.6

- **The transport sniff no longer misreads a packet boundary as a fault.** The 0.1.5 diagnostic
  classified each of the first video packets on its own first byte. VTM packets are arbitrary
  chunks of the MPEG-PS byte stream, so a packet starting mid-pack handed the check a mid-stream
  byte that read as `RTP` or `UNKNOWN` — which looks like a framing mismatch on a stream that is
  perfectly fine. The sniff now buffers a bounded prefix and scans it for a real signature (the
  MPEG-PS pack start code, the MPEG-TS sync grid), reporting the transport and the offset the
  signature sits at. It logs once, and it no longer depends on where the packet boundaries fell.

## 0.1.5

- **A stream that produces nothing can now be diagnosed, not guessed at.** FFmpeg's stderr was
  discarded, so when a camera sent video packets but no MPEG-TS came out (`bytes=0` in the
  connection log) there was no way to see why. Set `log_ffmpeg_stderr: true` and FFmpeg runs at
  `info` with its stderr logged, bounded to 20 lines and then a single suppression notice — the
  pipe is still drained, so FFmpeg cannot block on a full buffer. The same flag logs the detected
  payload transport (MPEG-PS, MPEG-TS, RTP or unknown) of the first video packets, which tells a
  framing mismatch apart from an encrypted-stream problem. Off by default: nothing changes unless
  it is turned on.

## 0.1.4

- **A camera timeout no longer wakes the camera straight back up.** When a session ended
  because the camera went offline mid-stream, the consumer (FFmpeg through go2rtc) reconnected
  instantly and the bridge served the new GET immediately — waking the camera again seconds
  after it had just fallen asleep. On a battery doorbell that loop is what triples the drain:
  the camera never gets a real sleep. The bridge now arms a cooldown when a session ends with
  `camera timeout`: the next session is withheld for `--timeout-cooldown` (30 s by default, `0`
  disables it) before a VTM session is opened, and the wait ends early if the consumer goes
  away. The deadline is fixed in time, so a reconnect loop cannot wake the camera more often
  than once per cooldown. "No client, no VTM" is unchanged: the cooldown is a pause between
  inbound requests, never a request the bridge originates.
- The closing connection now logs `camera went offline mid-stream; next wake delayed …` when the
  cooldown arms, so the delay can be lined up with Frigate, go2rtc and Home Assistant logs.

## 0.1.3

- **A stream session can no longer outlive the consumer that asked for it.** The bridge used to
  notice a consumer had gone only when it next tried to write to it — and with a battery camera
  asleep there is nothing to write, so a consumer that disconnected left the cloud session open.
  The keepalives holding that orphan open were the bridge's own, sent every 5 s, so it never
  timed out either. Measured on a CP4: a session still alive 155 s after its consumer had gone,
  with the camera kept awake the whole time. The request socket is now watched for a peer close,
  so the session ends within half a second whether or not video is flowing.
- **A camera that never wakes no longer holds a session either.** If no video arrives within
  `--first-video-timeout` (25 s by default, deliberately under go2rtc's hardcoded 30 s), the
  session closes itself. `0` disables the budget and restores the old wait-forever behaviour.
- **`first-video` and `first-byte` are now logged, with timestamps to the millisecond.** Every
  line carries an ISO-8601 local time with its UTC offset, and each session reports when the
  VTM opened, when the camera actually started sending, and when the consumer started receiving
  — so a wake-up can be measured against Frigate, go2rtc and Home Assistant instead of guessed.
  The closing line now also reports the bytes served and the video packets received.
- The connection log format changed accordingly: `closed after=20.700s reason='…' bytes=N
  video-packets=N active=N`. Anything grepping the old `closed after 20.7s` needs updating.
- The configured `log_level` now reaches the proxy. It never had: the second logging setup was
  a no-op, so `debug` behaved exactly like `info`. At `debug` the proxy also logs each
  consumer's request headers.
- **Documentation correction — gate Frigate with `enabled`, not `detect`.** Verified against
  Frigate 0.16–0.18: `detect`, `recordings` and `snapshots` change what Frigate does with the
  frames, not whether FFmpeg keeps pulling them; only `frigate/<camera>/enabled/set` stops the
  consumer. And go2rtc, a separate process, ignores that flag entirely — so any live view opens
  a consumer of its own regardless of it.
- Requires pyezvizapi 1.0.5 or newer.

## 0.1.2

- The proxy now runs in-process instead of shelling out to `pyezvizapi stream proxy`, so every
  HTTP connection is logged with an id, its source address and User-Agent, and the VTM session
  that opens and closes with it. This is what identifies a stuck consumer: if `active` never
  returns to 0 while nobody watches, the source address and `Lavf/…` User-Agent name it.
- The lifecycle is unchanged and confirmed on-demand: one connection opens one VTM session,
  closed the instant the client disconnects; the bridge generates no traffic of its own, and no
  retry or keepalive keeps a session alive without a client.
- Corrected the start-up log and README: the reachable endpoint is the Home Assistant host IP on
  the mapped port, never the `local-ezviz_stream_bridge` hostname (which does not resolve from a
  store add-on and made go2rtc fail with "no such host").
- README: the go2rtc/Frigate section now spells out the permanent-consumer trap for battery
  cameras — a `record` role or enabled `detect` never lets the camera sleep — and how to read
  the new connection logs.

## 0.1.1

- A missing serial now lists the account's cameras in the log, each with its serial and model,
  instead of only rejecting the empty field. Enter the credentials, leave the serial blank,
  start once, and copy the serial the log prints. Works from a stored token too, so it still
  helps on two-factor accounts.
- README: a proper "Finding the serial" section, and a corrected note — the account password is
  not the camera verification code, and the verification code is not needed at all.

## 0.1.0

First release.

Serves EZVIZ camera video as MPEG-TS over HTTP, one port per camera, for go2rtc, Frigate
and anything else that speaks FFmpeg. Built for cameras that expose no RTSP at all — the
video door viewers and battery models, where EZVIZ never implemented it.

- One supervised proxy per camera, restarted with a growing, capped delay.
- The EZVIZ session is established once and kept on `/data`; it is verified before every
  proxy start and renewed when the cloud stops accepting it.
- Accounts with two-factor authentication are reported as such instead of failing in a
  restart loop, with the one-off command that works around it.
- Pinned to `pyezvizapi` 1.0.5.0, with the flags the service relies on checked at build time.
