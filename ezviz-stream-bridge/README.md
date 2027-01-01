# EZVIZ Stream Bridge

Serves the video and audio from an EZVIZ camera as MPEG-TS over HTTP, so go2rtc, Frigate, or
anything else that speaks FFmpeg can use a camera that offers no RTSP.

> **Read this first.** A personal project, published as is and with no warranty: it is not a
> finished product nor a commercial one, and it will not become either. It was written in large
> part with an AI assistant, under human guidance and review.

## What this is for, and what it is not

Some EZVIZ devices — the video door viewers and several battery models — have no local video
interface whatsoever. Not RTSP disabled, not RTSP hidden behind a setting: never implemented.
EZVIZ's own *Network Open Port List and Usage Specification* lists RTSP and ONVIF for its IP
cameras and omits both for the "Video Door Viewers & Video Doorbells & Video Doorphones"
category. There is no menu to find and no firmware flag to flip.

This add-on is the way to get pictures out of those devices anyway.

**It reaches the camera through the EZVIZ cloud.** That is not a shortcut taken for
convenience, it is the only path these devices offer, and it has a consequence worth
understanding before installing: **with no internet connection, there is no stream.** If what
you want is a doorbell that keeps working when the line is down, no software gets you there —
that needs hardware with a native local interface.

What you do get is your camera in Home Assistant and Frigate, without the EZVIZ app.

## One setting to change in the EZVIZ app first

The one below is required. Neither of the two settings that used to be is any more, though both
still fail in ways that do not name themselves.

**Two-step verification can stay on** for the account. A fresh login may ask for the code EZVIZ
emails; the log says so, you put it in the `mfa_code` option, restart, and clear it once the login
has succeeded. Between logins the add-on renews its session in place, so the code almost never
comes up. (Home Assistant's own EZVIZ integration is stricter: it requires two-step verification
off, and rejects Google, Facebook, TikTok and other OAuth-based accounts too.) More under
**Two-factor authentication** below.

**Video encryption can stay on** for the camera. Since 0.2.0 the add-on decrypts it: turn on
`decrypt_encrypted_video` and fill in the camera's `verification_code` — the code printed on the
device label — which is the simplest key of all and skips the cloud entirely. Without a code
the bridge asks the EZVIZ cloud for the camera's media key; that request may instead send a
verification code to your email, and `media_key_code` carries it on the next restart. All of this
is under **Video Encryption** below.

The camera's six-letter verification code is only needed — and only in its own
`verification_code` field — when Video Encryption is on. It is not the account password:
do not put it there.

## Battery cameras, and whether Frigate's detect and record can be used

They can — but not by simply leaving them on, and the reason is worth understanding rather than
taking on trust.

Frigate's `detect` is an always-on puller: it holds the stream open for as long as it is
enabled. Every connection to this add-on opens a cloud session and makes the camera encode and
upload, so an always-on consumer means an always-encoding camera. On a 4600 mAh doorbell that
is roughly **hours of battery, not months** — the standby figure on the box assumes the radio
is asleep almost all the time.

So do not leave the camera enabled in Frigate permanently. But you can switch it on for the
moment that matters, which is what you actually want:

1. The doorbell or PIR event arrives in Home Assistant through the EZVIZ integration.
2. An automation publishes `ON` to `frigate/<camera>/enabled/set`.
3. After a minute or so, the same automation publishes `OFF`.

**Use `enabled`, not `detect`.** Verified against Frigate 0.16–0.18: `detect`, `recordings` and
`snapshots` change what Frigate does with the frames it already has, not whether FFmpeg keeps
pulling them — only `enabled` stops the consumer, and it does not exist before Frigate 0.16.
Note too that go2rtc is a separate process which knows nothing about that flag: any live view
— the Frigate UI, a dashboard card — opens a consumer of its own regardless.

Two measured numbers to set expectations, taken through this add-on on a CP4 over ten sessions
on 2026-09-23:

- **6–10 s from the request to the first byte**, and it is worth knowing which half is which. The
  wake-up — the camera starting to send — is the variable part: **0.8–4.8 s**, typically about
  one. FFmpeg identifying the stream is the fixed part: **≈5.2 s**, within 60 ms across those ten
  sessions. Whoever rang is still there, but the approach that triggered the event is already
  over. Event-gated recording on this hardware starts mid-scene; it cannot start before.
- **Keyframes every 4 s**, so Frigate's clips are cut on a 4-second grid.

There is no substream: detection runs on the full 1728×1080 HEVC feed, which costs more CPU
than the low-resolution `detect` stream Frigate normally expects.

Mains-powered EZVIZ cameras have none of these limits, but they usually do expose RTSP — in
which case you do not need this add-on at all.

## Configuration

```yaml
username: your@email.example      # EZVIZ *account* email — the one you log in to the app with
password: your-account-password   # the account password, NOT the camera verification code
region: apiieu.ezvizlife.com      # apiieu = Europe, apius = Americas, apiisgp = Singapore
allow_custom_region: false         # on only if region is a host outside *.ezvizlife.com;
                                   # off, such a region is refused at start-up instead of
                                   # failing at login as if the password were wrong
cameras:
  - serial: BB1234567             # the device serial — see "Finding the serial" below
    port: 8558
    verification_code: ""         # only for a camera with Video Encryption on — see below
log_level: info
log_ffmpeg_stderr: false          # true = log FFmpeg's own stderr, and the leading packets, when a
                                  # stream produces no output
audio_window: 2                   # seconds to read ahead for the camera's audio before starting
                                  # FFmpeg; 0 serves video only
mqtt_host: ""                     # empty = no telemetry. The Mosquitto add-on's hostname
                                  # (core-mosquitto) turns the telemetry on -- see the MQTT
                                  # section below
mqtt_port: 1883
mqtt_username: ""                 # only sent when set; a broker without logins stays empty
mqtt_password: ""
mqtt_tls: false                     # TLS to the broker; on for any broker not on this host
mqtt_discovery_prefix: homeassistant
telemetry_poll_interval: 30       # seconds between polls; Motion_Trigger is 60 s fresh, so the
                                   # poll has to sit clearly inside that window
motion_off_delay: 60              # seconds the motion entity stays on after the last alarm
reboot_token: ""                   # shared secret POST /reboot requires (X-Reboot-Token
                                   # header); empty = the endpoint answers 403 to everything
```


Six more options are optional and hidden until you enable *Show unused optional configuration
options*. Leave them out and the defaults apply:

```yaml
first_video_timeout: 25           # seconds a session waits for the camera's first video packet
                                  # before giving up; 0 waits indefinitely
timeout_cooldown: 30              # seconds a new session is held back after the camera went
                                  # offline mid-stream; 0 disables the pause
max_stream_duration: 3600         # optional hard cap on one shared upstream; 0 disables it
decrypt_encrypted_video: true     # decrypt a camera with Video Encryption on (see below)
media_key_code: ""                # the verification code from EZVIZ's email, when the cloud
                                  # asks for one before releasing the camera's key
mfa_code: ""                      # the verification code from EZVIZ's email, when the account
                                  # uses two-factor and a fresh login is needed (see below)
```

### Video Encryption

A camera with Video Encryption turned on in the EZVIZ app sends its video encrypted, and the
add-on serves it decrypted when `decrypt_encrypted_video` is on: the bridge fetches the camera's
media key from the EZVIZ cloud, keeps it under `/data`, and decrypts the stream itself. The key
survives restarts, so this costs the cloud one request per camera.

The simplest key is the camera's own verification code: fill in the `verification_code` field
next to the serial — the code printed on the device label, or whatever the EZVIZ app shows for
the camera under its encryption settings. It is the key the camera actually encrypts with, and
with it set the bridge never asks the cloud, so no verification email can trigger at all. If
the cloud-fetched key does not decrypt the stream — the log says the key does not look like
this camera's — set the code: the cloud's copy can be stale.

The cloud may answer a key request by emailing the account owner a verification code. That
email arrives within minutes; put the code in `media_key_code`, restart the add-on, and empty
the option again once the key is stored. A codeless request that was refused is not repeated
for a day — the log says when the next attempt will be.

Concurrent HTTP consumers for one camera share the same EZVIZ session and remux. A late consumer
joins the rolling stream; a slow one is disconnected if its bounded buffer fills. The upstream
closes when the last consumer leaves. `max_stream_duration` closes all consumers after the
configured lifetime; it is disabled unless explicitly set, and clients that reconnect start a
new upstream session. A consumer is also dropped if it stops accepting socket writes for five
seconds.

A slow-waking battery camera that keeps ending with `reason='no video'` may need a longer
`first_video_timeout` — but go2rtc gives up on a source after 30 s, so values above that only
help consumers other than go2rtc. The field accepts up to 120 s; anything higher is refused by
the options validation, and the cooldown and duration fields have their own caps (600 s and
86400 s).

Up to five cameras, on ports 8558-8562, one port each.

### Two-factor authentication

The add-on logs in to the EZVIZ cloud once and then keeps renewing the session, so a two-factor
account works the same as any other: the token under `/data` is refreshed in place and the
second factor never comes up. A code is only asked for when a fresh login is genuinely needed —
the first start, or the day the cloud retires the stored session.

When that happens the log says the account asked for a verification code, and EZVIZ emails one
to the account owner. Put it in `mfa_code`, restart, and clear the option once the login has
succeeded — the log reminds you, and an old code left behind would be tried by a later login.
Accounts without two-factor never need the option, and leaving it empty changes nothing.

### Finding the serial

The `serial` is the device serial, and it is **not** the six-letter verification code printed on
the camera — that is a different thing and will be rejected. Three ways to get it, easiest first:

1. **Let the add-on tell you.** Fill in `username` and `password`, leave `serial` empty, and
   start the add-on. It will fail — a camera needs a serial — but the log then lists every
   camera on your account with its serial:

   ```
   [ERROR] Cameras on this EZVIZ account -- copy a serial into the configuration:
   [ERROR]   BB1234567  Front door [CS-CP4-R100-6E2WPFBS]
   ```

   Copy the serial into the configuration and start it again. (This works from a stored token
   too, so it still helps right after a two-factor login.)
2. **In the EZVIZ app:** open the camera, *Settings → Device Information*; the serial is listed
   there, usually 9 characters. A doorbell kit pairs its chime and camera under one hyphenated
   serial (`BK2099082-BK2096757`): copy it as printed, hyphen included.
3. **On the device label:** the serial is printed near the QR code, on the body or in the
   manual — distinct from the verification code beside it.

## Using it from go2rtc and Frigate

**Map the port first.** Open the add-on's *Network* tab, set the host port for `8558/tcp` to
`8558`, Save, then fully **Stop and Start** the add-on (not Restart — a port change only takes
effect when the container is recreated). The stream is then reachable at
`http://<home-assistant-ip>:8558/BB1234567.ts`.

Do **not** use an add-on hostname like `local-ezviz_stream_bridge` — it does not resolve from a
store-installed add-on's container, and go2rtc fails with "no such host". Use the Home Assistant
host IP, which the Frigate add-on already knows (it logs `Got IP address from supervisor: …`).

go2rtc, in Frigate's configuration:

```yaml
go2rtc:
  streams:
    doorbell:
      # The ffmpeg: prefix is required — the source is MPEG-TS and go2rtc must demux it.
      # #video=h264 transcodes the camera's HEVC to H.264 so the browser live view shows a
      # picture (HEVC over WebRTC/MSE is usually a black screen). It costs CPU; drop it if you
      # only run detection and never open the live view.
      - "ffmpeg:http://<home-assistant-ip>:8558/BB1234567.ts#video=h264#audio=aac"
```

### Battery cameras: do not give Frigate a permanent role

This is the setting that decides whether the camera lasts months or days. **Every consumer that
stays connected keeps a cloud session open and the camera encoding**, and the add-on faithfully
serves whoever connects — it never generates traffic on its own. A camera left enabled in
Frigate is exactly that consumer: its FFmpeg pulls the stream continuously for as long as the
camera is enabled, whatever `detect` is set to. A `record` role adds a second one.

For a battery doorbell, give the input a single `detect` role, no `record` role, and switch the
whole camera on only for the length of an event, driven by the camera's own motion sensor:

```yaml
cameras:
  doorbell:
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/doorbell
          roles: [detect]     # no record role: that would be a second permanent consumer
    detect:
      enabled: true           # decides what Frigate does with the frames, not whether it pulls
    record:
      enabled: false
```

Note what is *not* in that snippet: `enabled: false`. Frigate records the camera's configured
value as `enabled_in_config` at start-up and **refuses `enabled/set = ON` over MQTT for a camera
that is disabled in the config** — setting it there would leave the switch permanently dead.
Leave `enabled` at its default and have the automation publish `OFF` once when Home Assistant
starts, which is also what puts the camera back to sleep after a Frigate restart: up to 0.17
Frigate does not remember the runtime state, so a restart brings the camera back enabled.

An automation flips `frigate/doorbell/enabled/set` ON when `binary_sensor.<doorbell>_motion`
fires and OFF a minute later. Note the numbers, measured through the add-on: 6–10 s to the first
byte, of which 0.8–4.8 s is the camera waking and ≈5.2 s is FFmpeg identifying the stream;
keyframes every 4 s — so an event-gated recording starts mid-scene, six to ten seconds after the
trigger. That is a hardware limit, not a setting.

### Event-gated in practice: two Home Assistant automations

A worked example of the pattern this add-on exists for. **Adapt the entity ids** — every one of
them below is a placeholder, and two of them come from components that name entities after
*your* device and camera names:

| entity | who creates it | notes |
|---|---|---|
| `binary_sensor.ezviz_doorbell_motion` | the **official EZVIZ integration**, or this add-on's MQTT telemetry (see the next section) | **Not** from Frigate. With the official integration the name follows your EZVIZ device name; with this add-on's telemetry it is `binary_sensor.<device>_motion`. Find yours under *Developer tools → States* and substitute it |
| `binary_sensor.doorbell_person_occupancy` | Frigate (via the Frigate HA integration) | Named after the **Frigate camera**, here `doorbell` |
| `image.doorbell_person` | Frigate (via the Frigate HA integration) | Same, the last person snapshot |
| `person.user_1`, `notify.mobile_app_user_1` | your Home Assistant | Placeholders for your people and phones |
| `alarm_control_panel.home_alarm` | your alarm, **if you have one** | Entirely optional — see the note under the second automation |

The chain is:

```
EZVIZ integration motion sensor  (the only signal available while the camera sleeps)
   -> MQTT frigate/doorbell/enabled/set = ON
      -> Frigate starts its FFmpeg, go2rtc opens this add-on, the bridge opens one cloud session
         -> detection, tracking and recording, for as long as the camera stays enabled
            -> Frigate's own person detection
               -> a Home Assistant notification with the snapshot
```

Responsibilities stay separated: EZVIZ decides *when there is something to look at*, Frigate does
the looking, Home Assistant does the telling.

**1. The stream lifecycle.**

```yaml
alias: Doorbell - Frigate lifecycle
description: >
  Enables the Frigate camera while the EZVIZ motion sensor reports activity, and disables it
  again 60 seconds after that activity stops. The camera streams only around events.
triggers:
  - trigger: state
    entity_id: binary_sensor.ezviz_doorbell_motion
    to: "on"
  - trigger: state
    entity_id: binary_sensor.ezviz_doorbell_motion
    to: "off"
    for:
      seconds: 60
actions:
  # The current state is read again here rather than trusted from the trigger: with
  # mode: restart a returning motion cancels the pending run, and this keeps the published
  # command consistent with what the sensor actually says at the moment of publishing.
  - choose:
      - conditions:
          - condition: state
            entity_id: binary_sensor.ezviz_doorbell_motion
            state: "on"
        sequence:
          - action: mqtt.publish
            data:
              topic: frigate/doorbell/enabled/set
              payload: "ON"
      - conditions:
          - condition: state
            entity_id: binary_sensor.ezviz_doorbell_motion
            state: "off"
        sequence:
          - action: mqtt.publish
            data:
              topic: frigate/doorbell/enabled/set
              payload: "OFF"
mode: restart
```

`enabled` is the only Frigate switch that stops the stream being consumed — see the section
above. `mode: restart` is deliberate: motion returning inside the 60 seconds cancels the pending
shutdown. Note the triggers carry no `from:` clause on purpose: an entity that goes
`unavailable → on` (an integration hiccup, a cloud error) would otherwise never fire, and a
Home Assistant restart re-arms the off-branch by itself as the sensor settles.

**2. The notification.**

```yaml
alias: Doorbell - person detected
description: Critical notification with a snapshot when Frigate sees a person at the door.
triggers:
  - trigger: state
    entity_id: binary_sensor.doorbell_person_occupancy
    from: "off"
    to: "on"
    for:
      seconds: 3
conditions:
  # OPTIONAL. Delete this whole block to be notified every time. It exists so the phone only
  # buzzes when nobody is home, or when the alarm is armed; `alarm_control_panel.home_alarm`
  # is only an example — plenty of installations have no alarm entity at all.
  - condition: or
    conditions:
      - condition: template
        value_template: >
          {{ states('person.user_1') != 'home' and states('person.user_2') != 'home' }}
      - condition: state
        entity_id: alarm_control_panel.home_alarm
        state:
          - armed_away
          - armed_home
actions:
  - action: notify.mobile_app_user_1
    data:
      title: Someone at the door
      message: A person was detected at the door.
      data:
        image: /api/image_proxy/image.doorbell_person
        push:
          sound:
            name: default
            critical: 1
            volume: 1
  - action: notify.mobile_app_user_2
    data:
      title: Someone at the door
      message: A person was detected at the door.
      data:
        image: /api/image_proxy/image.doorbell_person
        push:
          sound:
            name: default
            critical: 1
            volume: 1
mode: single
```

#### What this buys, and what it costs

The point is the battery: the camera streams for a minute or two per event instead of
permanently. Everything below is the price, stated up front.

- **The notification is 25-60 seconds late, and that is a floor, not a tuning problem.** The
  official EZVIZ integration polls the cloud every 30 s, and its motion sensor is really
  "an alarm arrived within the last 60 s" rather than "motion is happening now". Add Frigate's
  own start-up (its watchdog checks the enabled flag every `ffmpeg.retry_interval`, 10 s by
  default) and the few seconds this add-on needs to open the cloud session and fill FFmpeg's
  probe. **You capture the tail of an event, not its beginning**: whoever rang is still there;
  whoever walked past is already gone.
- **A Frigate restart leaves the camera enabled.** Up to Frigate 0.17 the runtime enabled state
  is not remembered, so a restarted Frigate comes back with the camera enabled and starts
  consuming again. This example does not cover that — the next motion cycle turns it off, which
  may be hours away. If that matters to you, add a third trigger on the MQTT topic
  `frigate/available` with payload `online` and publish `OFF`.
- **`person_occupancy` can be left stale.** If the camera is disabled while a person is still
  tracked — someone standing still stops producing motion long before they leave — Frigate stops
  updating the topic and the sensor keeps its last value until frames flow again. The `off → on`
  edge of the next event can then be missed. A trigger on the MQTT topic `frigate/events`
  filtering `type: new` and `label: person` is immune to this, at the cost of a template.
- **The live view is a separate consumer.** go2rtc is a different process and knows nothing
  about the `enabled` flag, so opening the Frigate live view — or a dashboard card that streams
  — wakes the camera regardless of these automations, for as long as the page is open. That is
  not a fault to compensate for in an automation; it is worth knowing before leaving a tab open.

### Seeing who is connected

The add-on logs every HTTP connection with an id, its source address and User-Agent, and the
VTM session that opens and closes with it:

```
2026-08-18T09:03:04.118+02:00 [INFO] [HTTP] conn=7 connected from=192.0.2.1:41682 ua=Lavf/62.3.100 active=1
2026-08-18T09:03:04.119+02:00 [INFO] [HTTP] conn=7 subscribed to shared stream
2026-08-18T09:03:04.121+02:00 [INFO] [VTM]  conn=7 shared session opening
2026-08-18T09:03:04.530+02:00 [INFO] [VTM]  conn=7 session opened after=0.412s
2026-08-18T09:03:10.298+02:00 [INFO] [VTM]  conn=7 first-video after=6.180s
2026-08-18T09:03:10.812+02:00 [INFO] [HTTP] conn=7 first-byte after=6.694s
2026-08-18T09:04:13.905+02:00 [INFO] [VTM]  conn=7 shared session closed reason='client gone' consumers=1
2026-08-18T09:04:13.906+02:00 [INFO] [HTTP] conn=7 subscription closed
2026-08-18T09:04:13.907+02:00 [INFO] [HTTP] conn=7 closed after=69.789s reason='client disconnected' bytes=41217536 video-packets=3187 active=0
```

`active` is how many streams are live right now. If it never drops to 0 while nobody is watching,
a consumer still has a permanent role — the source address and `Lavf/…` User-Agent (FFmpeg,
i.e. go2rtc) tell you which one. With everything event-gated, `active` should sit at 0 between
events.

The two timings are the ones worth reading. **`first-video`** is when the camera actually started
sending: it measures the wake-up, and its absence means the camera never woke (the session then
closes itself, `reason='no video'`). **`first-byte`** is when the consumer started receiving; the
gap between the two is FFmpeg's probe, not the camera. Both timestamps carry milliseconds and an
explicit UTC offset, so they line up directly with Frigate's, go2rtc's and Home Assistant's logs.

The capture above is from 2026-08-18 and its numbers are not today's: the wake-up was slower then
(6.2 s) and the gap much shorter (0.5 s, against the ≈5.2 s measured on 2026-09-23). The wake-up
varies with the camera and the cloud; what made the gap differ between August and September is
not known.

`reason` says how a session ended: `client disconnected` (the consumer went away — noticed within
half a second, even when no video was flowing), `no video` (the camera never woke within the
budget), `stream ended`, `camera timeout`, `no parameter sets` (the stream carried no usable
parameter sets — a mid-GOP join whose camera never sent them), `session expired`, `slow consumer`
(a reader that fell too far behind was disconnected so the others keep flowing), `maximum stream
duration reached` (only with `max_stream_duration` set) or `error`. Both a `camera timeout` —
the camera went offline mid-stream — and a `no video` — it never woke — and a `no parameter
sets` arm the cooldown before the next session may open, so a reconnect loop in the consumer
cannot knock the camera straight back up: the pause starts at `timeout_cooldown` seconds and
doubles with every further failed wake-up, up to five minutes; the log announces it with
`next wake-up held back for …`, the wait ends early if the consumer leaves, and the first frame
that does arrive resets the count. `timeout_cooldown` tunes the starting pause (`0` disables
the cooldown altogether).

`session expired` means the EZVIZ cloud stopped accepting the add-on's session while the
stream was running. The camera's proxy then restarts on its own: the bridge renews the session
(or logs in again) and the next request works, with no restart of the add-on needed.

A camera does not always send MPEG-PS. This family sends both that and RTP carrying H.264 or
HEVC, and no single FFmpeg input format reads both — so the add-on reads the leading video
packets of every session, decides the transport from them, and depacketizes an RTP payload into
an elementary stream before starting FFmpeg with the codec as its input format. An MPEG-PS
stream is unaffected: same demuxer, same bytes. The cost is up to eight packets of added
latency per session, because the decision has to be made before FFmpeg exists.

A camera that sends its video as RTP sends its sound there too, under a second payload type:
RFC 3640 `MPEG4-GENERIC` in `AAC-hbr` mode. The AAC Access Units those payloads carry are unwrapped
and reframed as ADTS, and FFmpeg gets a second input for them. Of the configuration that framing
needs, the sample rate comes from the family's convention, since nothing in the payload names one,
while the channel count is read from the Access Units themselves. The session logs the
configuration it used, whether that count was read from the stream or fell back to the default, how
many payloads it could not read at all, and the measured interval between the packets beside the
sample rate that interval implies, which is the only cross-check the rate can have.

It costs a short read-ahead, and only a camera with no audio pays it. FFmpeg has to be told about
that input before it starts, because an input it opens and never gets a frame from blocks it for
good, so the session keeps reading for up to `audio_window` seconds to find the payload. A camera
whose audio starts with its video pays nothing; one that never sends audio pays the window, once per
session, and `audio_window: 0` turns the audio path off. If the camera's audio then stops
mid-session, that input is ended after five seconds of silence so the video keeps flowing, because
FFmpeg stops muxing altogether on an input with no data in it. Audio the sink cannot hand over is
counted, and the session warns with the byte count rather than losing sound quietly.

If a camera sends video but the consumer receives nothing — `first-video` appears and `bytes`
stays 0 — set `log_ffmpeg_stderr: true`. FFmpeg's own diagnostics are then logged, bounded to 20
lines and then a single suppression notice, instead of being discarded, together with the
detected payload transport (MPEG-PS, MPEG-TS, RTP or unknown) of the leading payload and the
offset its signature sits at — the same reading the demuxer was chosen from, so a diagnostic
that disagrees with the demuxer is itself the bug. The sniff buffers across VTM packets, so a
packet boundary cannot hide an MPEG-PS or MPEG-TS signature. That is what distinguishes a
framing mismatch from an encrypted stream.

When the transport is anything other than MPEG-PS, the first eight packets of the session are
also printed — or all of them, if the session ends first: length, decoded RTP header fields,
the leading 64 bytes, and the payload sliced out at the offset `pyezvizapi`'s own unwrap
computes. That last line is what says where the video actually starts and which codec it is,
which the 24-byte head cannot: an RTP header alone is 12 bytes plus up to 60 bytes of CSRC list
plus a variable-length extension.

A session whose RTP stream carries a second payload type reports what each type carried: how
many packets, how many of them held media at all, and the size range of those payloads. With the
diagnostic on, the first bytes of each type's first media packet are printed too — which is what
tells a second media stream apart from more of the camera's own metadata.

## MQTT telemetry: the camera's state, without the official integration

Since 0.2.9 the bridge can also publish what a camera *is*, not just what it shows. Set
`mqtt_host` (the Mosquitto add-on answers to `core-mosquitto`) and every configured camera
appears in Home Assistant as one MQTT device, discovered by the bridge:

- a `motion` binary sensor, "an alarm within the last 60 s" -- the same window and the same
  signal the official integration's sensor uses, so an automation written against one reads
  the same with the other. It is armed by the push connection when that channel delivers and
  by the status poll otherwise (on accounts where the push never delivers, the poll is the
  source that does), and it stays on for `motion_off_delay` seconds after the last alarm;
- the sensors a camera reports: battery, PIR status, the last alarm's type, name and time,
  the local and WAN address, the supported channels, the firmware. The last alarm's
  *picture* is deliberately not exposed: the cloud serves it Hik-encrypted
  (`hikencodepicture`, a key only the device's verification code opens) with a content type
  no Home Assistant entity renders, so no entity can honestly show it;
- the binary states: whether the camera is on the alarm schedules, whether its stream is
  encrypted, whether a firmware update is available;
- the switches the camera actually has (light, sound, infrared, sleep, privacy -- a camera
  reporting only two of them discovers only two), plus the alarm sound mode as a select;
- two availability topics per entity: the bridge's last will, and a per-camera one that goes
  offline when the cloud stops answering for that camera alone. A failed account-wide poll
  publishes nothing -- one blip is not every camera going dark -- and three failed passes in
  a row mark every camera offline until a pass succeeds again.

One device per camera, its serial the only identifier. Versions up to 0.3.2 also carried a
bridge-wide identifier on every camera, and Home Assistant merges devices on *any* matching
identifier — so every configured camera folded into one device, named after whichever camera
the registry processed first. Existing installs coming from those versions: delete that merged
device once; the next poll (30 s by default) re-discovers each camera on a device of its own.

Removing a camera from the options is visible in Home Assistant too: on the first start after
the removal the bridge deletes the camera's discovery configs and marks it offline, so the
device does not sit there, available, with frozen states forever. The serials that were
published are remembered next to the session token (`ezviz_published_serials.json`).

Toggling a switch or picking a sound mode publishes to the command topic, the bridge calls the
same cloud API the EZVIZ app uses, and then republishes what the camera reports back. A command
the camera refused does not look successful: the toggle snaps back to the truth.

Three things worth saying plainly. First, the entities exist to *replace* the official
integration, whose entities cover the same ground -- except its camera entity and its PTZ
buttons, which this bridge has no answer for: the video is Frigate's business here, and a
PTZ owner who removes the integration loses the buttons. Second, none of this is local: the
push, the status and the commands travel through the EZVIZ cloud, because these cameras have
nothing else to talk to -- the measured account of that is in the [main repository's
investigation](https://github.com/Stinocon/ezviz-stream-bridge/blob/main/docs/investigation.md).
The broker, the discovery and the automations are yours; the data source is not. Third, anyone
who can publish to the broker can command these entities, privacy mode included: an open
broker hands the LAN the ability to blind the camera. Give the broker credentials and ACLs
before turning the telemetry on. The command topics are `ezviz/<serial>/<entity>/set` and the
bridge subscribes to them, so the ACL is what stands between the LAN and your cameras -- the
bridge itself adds no authentication of its own (TEL-02). A Mosquitto ACL that separates the
two roles looks like this:

```
# the bridge's login: it publishes states and discovery, and subscribes to commands
user ezviz-bridge
topic readwrite ezviz/#
topic write homeassistant/#

# Home Assistant's login: it reads states and publishes commands, nothing else
user homeassistant
topic read ezviz/#
topic read homeassistant/#
topic write ezviz/+/+/set
```

(The discovery prefix is `homeassistant` by default; adjust the two `homeassistant/#` lines if
`mqtt_discovery_prefix` is set to something else. Home Assistant's own MQTT integration logs in
with the credentials you give it -- use a dedicated user, not the bridge's.)

The poll reads cloud-side data and never wakes a battery camera, and the push connection is
account-wide, so one telemetry process serves every camera.

Since 0.3.0 the push is the library's channel-99 worker, which owns the connection and
reconnects by itself: the telemetry watches its diagnostics instead of re-registering, and
restarts the process only for failures a fresh one fixes -- a worker gone fatal, a session
the cloud stopped accepting, a channel that never reaches connected again. This account's
alarms have yet to arrive over it even once (the measured comparison is Finding 13 in the
main repository's investigation) -- which is why the poll is also a motion source: the
status carries `Motion_Trigger`, true for the sixty seconds after an alarm, and a poll at
exactly sixty misses every alarm its own latency pushes past that window. The default is
thirty, which is also the latency the official integration's sensor always had. The first
login after the upgrade
migrates the account to the channel-99 push profile, best-effort: if the migration wants
its own verification code, the add-on says so in the log and finishes it on the next login
with the code in the mfa_code option -- video and the motion poll run meanwhile.

Since 0.3.1 the push's health is a sensor instead of a log line: `sensor.ezviz_bridge_push`
(the id is declared, not composed; one bridge-level diagnostic entity, on its own
"EZVIZ Stream Bridge" device) publishes one stable word per transition -- `connected`, `down`
(the worker is negotiating or retrying, which a start-up and every cut are), `off` (no push:
the token has not migrated yet), `failed` (the process is exiting because of the push: a fatal
worker, a dead session, or a channel that never connected again). The migration's sequence is
`off` → `down` → `connected`, so trigger on `to: "connected"`; `failed` is what a restart loop
reads like. The state is published on change and re-asserted after a broker reconnect, and the
discovery rides every poll like the cameras' own, so a broker restart heals on the next pass.

## Credits

The whole EZVIZ protocol implementation is
[pyezvizapi](https://github.com/RenierM26/pyEzvizApi) by RenierM26 — the reverse engineering
of the cloud API and the stream framing all live there. This add-on keeps a session alive, a
proxy running per camera, and the demux that turns RTP into what FFmpeg can read.

Source: [Stinocon/ezviz-stream-bridge](https://github.com/Stinocon/ezviz-stream-bridge).
