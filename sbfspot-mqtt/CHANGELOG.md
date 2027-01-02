# Changelog

## 0.3.0 - THE READING STOPS PASSING THROUGH A SHELL

- **WHAT CHANGED**: `sbfspot-mqtt` moves to `v0.2.0`. The reading no longer reaches the program
  through upstream's MQTT publisher hook. That hook substituted the raw inverter data into a
  shell command line and ran it with `system(3)`, so a single quote inside an inverter-reported
  string — the inverter's name above all — would have been executed as shell, as root, in a
  container that shares the host network. The reading now leaves SBFspot as a **spot CSV**, which
  the program parses and publishes itself: a CSV is data, not code, and nothing the inverter
  reports ever reaches a shell. The `publish` subcommand, which existed only as that hook's
  target, is gone. Two smaller things ride along: a value the inverter does not report is now
  **left out of the reading instead of published as zero** (upstream's MQTT path wrote `0.0` for
  a missing temperature), and the broker connection gained optional **TLS** (`mqtt_tls`,
  `mqtt_tls_insecure`) for a broker that is not the Supervisor's local one.
- **WHY**: the hook's command injection was inherited from upstream and could not be fixed from
  inside the program — the shell ran before the program was ever invoked. The CSV is upstream's
  own machine-readable output, written in the same poll, with the same values and units; moving
  to it removes the injection, the malformed-JSON repair hack, and the read-back of the state
  topic (the payload is in hand, so an older retained reading can no longer be mistaken for the
  current one). Missing data becoming zero is exactly the kind of quiet wrongness an energy
  dashboard should never see.
- **UPDATING**: nothing to configure. The entities, their unique IDs, the MQTT topics and the
  add-on options are unchanged, so history and dashboards keep working. The device page keeps
  its firmware version: the program captures it with one best-effort verbose call after the first
  successful poll, because the CSV does not carry it. Three payload-contract notes for anything
  that templated off the state topic directly: `InvClass` and `InvSwVer` no longer arrive in the
  reading (the firmware version reaches the device registration instead), and `InvSerial` is now
  a JSON string rather than a number — it is an identifier, and a leading zero must survive it.
  A plant name may now contain a quote (it only ever mattered to the shell command line); a
  slash is still refused, because SBFspot builds the CSV's file name from it, and a line break in
  any option value is refused outright. If you ran `sbfspot-mqtt publish` by hand outside the
  add-on, that subcommand no longer exists — `discover` still takes a payload on stdin.

## 0.2.4 - THE HANG IS NAMED IN THE LOG

- **WHAT CHANGED**: `sbfspot-mqtt` moves to `v0.1.5`. A poll killed by the 180 s bound is named
  for what it is in the log — the Bluetooth socket to the inverter died mid-session — instead of
  wearing the asleep-or-out-of-range prose a refused poll wears. The troubleshooting page also
  carries the `recv() returned an error: 103` / `send() returned an error: 107` signature now,
  with what the add-on does about it and where the drop itself has to be fixed.
- **WHY**: a sleeping inverter and a dead socket are different diagnoses, and the log is where
  the reader makes them. The signature arrived in a real log — three and a half hours of silence
  after a mid-session socket death — with nothing on the page to say what it meant.
- **UPDATING**: nothing to configure. The add-on restarts on the new program.

## 0.2.3 - A HANG IS A FAILED POLL

- **WHAT CHANGED**: `sbfspot-mqtt` moves to `v0.1.4`. A poll that does not come back — SBFspot
  blocked on a Bluetooth socket that died mid-session — is killed after 180 s and counts as an
  ordinary failed poll: the loop explains the first one, marks the entities `unavailable` after
  three, and keeps trying every interval, instead of going silent until somebody restarts the
  add-on.
- **WHY**: a Bluetooth socket that fails mid-session (`recv() returned an error: 103`, then
  `send() returned an error: 107`) once left the bridge silent for three and a half hours: SBFspot
  never returned, and the loop's failure handling was still waiting for a poll that would never
  end. A bridge that recovers on its own beats one that needs a restart nobody is watching for.
- **UPDATING**: nothing to configure. The add-on restarts on the new program.

## 0.2.2 - RETIREMENT ON REQUEST

- **WHAT CHANGED**: `sbfspot-mqtt` moves to `v0.1.3`. Deleting the configuration of a channel a
  reading no longer carries now happens only in the poll loop, which knows the reading is complete:
  the `discover` subcommand needs `--retire`, so a payload somebody typed can no longer empty a
  device by accident. A serial carrying an MQTT wildcard is refused before it can reach a topic. And
  the pages no longer say that an inverter nobody named reports an empty name — it reports its
  serial, which is why the device is named after its model instead.
- **WHY**: retiring is a claim about the payload — that it is a whole reading — and only the poll
  loop is in a position to make it. With the claim implied by default, a payload carrying a single
  known key deleted the rest of that inverter's entities.
- **UPDATING**: nothing to configure. The add-on restarts on the new program.

## 0.2.1 - A NAME, AND DISCOVERY THAT CAN SHRINK

- **WHAT CHANGED**: `sbfspot-mqtt` moves to `v0.1.2`. An inverter nobody named in Sunny Explorer is
  named after its model instead of `SN: <serial>`; a discovery channel that stops appearing in a
  reading is deleted from the broker instead of left behind; the start-up line states the interval
  the loop actually keeps; and the documentation no longer sends you to the Sunny Beam's menu for a
  Bluetooth address that is not there.
- **WHY**: the first two came out of the first run against a real inverter, from the log rather than
  from a test. An inverter nobody named in Sunny Explorer reports its own serial as its device name,
  which the page already carries as the serial number — and the entity set of a discovery-driven
  integration has to be able to shrink, or a firmware that drops a channel leaves behind an entity
  nobody can get rid of.
- **UPDATING**: nothing to configure. The add-on restarts on the new program. The three
  permanently-zero DC-string entities of an inverter whose array uses one string input stay where
  they are, and can be disabled in Home Assistant if they are in the way.

## 0.2.0 - THE PROGRAM MOVES OUT

- **WHAT CHANGED**: the poll loop, the configuration generator, the publisher hook and the MQTT
  discovery are now [Stinocon/sbfspot-mqtt](https://github.com/Stinocon/sbfspot-mqtt), pinned to
  `v0.1.1` in the Dockerfile and installed as a single executable. What stays here is the packaging:
  the add-on options, the Supervisor's MQTT service, and two s6 scripts that start the program and
  mark the inverter offline when it stops.
- **WHY**: that code is not add-on-specific. It takes files and paths and needs no Home Assistant,
  so it can be run, tested and forked on its own — which four files inside a packaging directory
  could not be. Its tests live with it now, against a real broker, on every change.
- **THE CONTRACT IS CHECKED FROM BOTH SIDES**: `sbfspot-mqtt-ci.yml` clones the pinned tag, runs the
  program's own gate, and re-asserts the subcommands and the option names the service scripts call,
  so a rename on either side fails in CI rather than on somebody's Raspberry Pi.
- **PATHS**: SBFspot now sits in `/usr/bin/sbfspot/` with its timezone database and tag list beside
  it, and the program at `/usr/bin/sbfspot-mqtt`. The SBFspot configuration is a temporary file per
  poll rather than a file in `/data`, so the inverter's password no longer outlives the poll that
  needed it.
- **NOTHING ELSE MOVED**: the entities, the MQTT topics and the add-on options are unchanged, so an
  update from 0.1.x keeps every entity and its history.

## 0.1.0 - FIRST RELEASE

- **WHAT IT DOES**: polls an SMA Sunny Boy over Bluetooth with SBFspot and publishes the reading
  to Home Assistant over MQTT discovery — power, energy today and total, status, temperature, DC
  voltage/current/power per string, grid frequency, operating hours and the inverter's clock.
- **READ-ONLY, WHICH TOOK TWO LINES**: `-settime` is never passed, and the generated configuration
  sets `SynchTime=0`. Upstream's default for it is 1, and on a Bluetooth connection that writes the
  plant clock to the inverter on **every** poll — so the add-on would have written to the inverter
  once a minute while claiming not to. Nothing here writes to the inverter.
- **BUILT FROM SOURCE, PINNED**: SBFspot `V3.9.12`, `make nosql`, fetched at image build time and
  never vendored. The tag is the only place the build refers to it; the README and this file name
  the version too, and nothing keeps prose in sync — the Dockerfile is the one that decides what
  gets compiled.
- **AN EMPTY VALUE NO LONGER COSTS EVERY SENSOR**: upstream's `to_keyvalue()` ends with
  `boost::replace_all(key_value, "\"\"", "\"")`, which turns an empty string value into an
  unterminated string: `"InvName": ""` arrives as `"InvName": "` and the whole payload fails to
  parse. The publisher repairs exactly that case
  and republishes it, rather than turning one missing name into an add-on that looks like it cannot
  reach the inverter. A payload truncated by a `'` in a name is still refused, with the raw text in
  the log: that one cannot be repaired, and a half-payload is worse than a failed poll.
- **A BROKER RESTART NO LONGER STOPS THE ADD-ON**: publishing the availability topic is guarded, so
  a Mosquitto (or Home Assistant) restart mid-poll does not end the poll loop and halt the add-on
  through the `set -e` that was supposed to protect it.
- **THE MQTT PASSWORD IS NOT IN SBFSPOT'S COMMAND LINE**: it comes from the Supervisor's MQTT
  service when the options leave the broker empty, and reaches `mosquitto_pub` from a mode-600 file
  rather than through the shell string upstream builds, prints in its log and hands to `system(3)`.
  It does still appear as `-P` on `mosquitto_pub`'s own argument list, which the README states
  rather than pretends away.
- **UNAVAILABLE, NOT STALE**: three failed polls in a row publish `offline`, the entities go
  unavailable, and the next successful poll brings them back; stopping the add-on publishes
  `offline` too, so a stopped bridge does not leave hour-old values looking current. A failed poll
  is routine — the inverter sleeps, or another Bluetooth master took the connection — so it does
  not halt the add-on, while a start that cannot succeed does.
- **THE DC STRINGS ARE ALWAYS TWO**: the discovery is published from the first real reading, so
  the sensors describe the inverter that answered. One caveat is worth knowing in advance: upstream
  seeds both MPPT slots before every reading, so `PDC`/`IDC`/`UDC` always expand to string 1 *and*
  string 2, and a single-string inverter reports the second as 0. The other channels behave the
  same way — the list requested is fixed, and a model without a channel answers `0` or `?` — so a
  constant zero on the device page is the inverter not having that channel, not a fault. The
  add-on logs a key it has no mapping for rather than inventing one.
- **BUILD-TIME GATES**: the image fails to build if the compiled SBFspot cannot run, or if `ldd`
  finds a library it does not have. Debian's boost runtime packages are versioned, and a missing
  one would otherwise surface as a container that starts and dies at the first poll.
- **CHECKED BEFORE RELEASING**: against a disposable Home Assistant in a container, the discovery
  payloads create 17 entities under one device — 11 fixed sensors plus six for the two DC strings —
  with the expected units, device classes and state classes, and they follow the availability topic
  in both directions.
