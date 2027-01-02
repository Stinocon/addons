# Home Assistant Add-on: iAlarm MQTT Bridge (Enhanced)

🚀 **Enhanced iAlarm MQTT integration with critical bug fixes and clean entity naming.**

This add-on allows you to control iAlarm systems (antifurtocasa365, Emooluxr, Casasicura and other Meian/Focus clones) via the enhanced ialarm-mqtt library with professional entity naming and bug fixes.

## 🔧 Enhanced Features

This enhanced version includes **critical fixes and improvements** over the original:

- ✅ **Fixed bugs #45 and #51** - Entity name flip-flop and HA 2024.2+ compliance
- ✅ **Clean entity naming** - No more ugly _2, _3, _4 suffixes (e.g., "Cantina", "Cantina Stato", "Cantina Batteria")
- ✅ **MQTT prefix `ialarm-v2`** (vs `ialarm` in original)
- ✅ **Unique device identifiers** - No Home Assistant entity conflicts
- ✅ **Enhanced logging** and discovery management
- ✅ **Professional branding** - Antifurto365 manufacturer with customizable naming
- ✅ **Configurable arm modes** - `supportedFeatures` (default Home/Away) hides the unused Night/Vacation/Custom-bypass buttons
- ✅ **Zone ID indicators** - optional `zoneId` feature: a per-zone "Zone ID" sensor plus a global `id → name` directory sensor for automations
- ✅ **Bridge diagnostics** - optional `diagnostics` feature: link health, last successful poll and error counters as HA entities instead of log lines
- ✅ **No history gaps on restart** - entities are updated in place instead of being deleted and recreated at every start
- ✅ **Survives an unreachable panel** - reconnects with exponential backoff (5s → 60s) instead of hanging until the add-on is restarted
- ✅ **Commands don't fight the polling** - arm/disarm and bypass suspend the status polling while they run, with a watchdog to resume it
- ✅ **Node 18** - the image left Node 16, out of support since 2023 (no Home Assistant base image offers Node 20 yet)

> ⚠️ **Disclaimer — "vibecoded".** The enhancements and fixes listed above were *vibecoded*:
> developed with AI assistance rather than hand-written by a maintainer with deep knowledge
> of the codebase. They are tested as documented and work for the maintainer's setup, but use them
> at your own risk.

## ⚠️ Note on concurrent connections

A read-only probe of the panel (documented in `docs/panel-protocol-notes.md` in the bridge repo) observed it accepting **multiple simultaneous client sessions** without disturbing an existing one, so running two bridges side by side may work on this firmware. That is an observation on one end-of-life firmware, not a guarantee: the bridge is designed around a single socket, and running the original and this enhanced version simultaneously remains untested. This enhanced version provides better configuration options and can replace the original addon:

```yaml
branding:
  prefix: "ialarm-v2"              # MQTT topic prefix (vs "ialarm" in original)
  uniqueIdSuffix: "_ialarmv2"      # Prevents HA entity conflicts  
  deviceNameSuffix: " (Enhanced)"  # UI clarity
  manufacturer: "Antifurto365"     # Custom manufacturer
```

**Result:** Your devices will appear as "iAlarm Security Panel (Enhanced)" with topics under `ialarm-v2/*` and clean entity names.

## Compatible Models

Some compatible alarm system models:
* ST-IVCGT
* Antifurtocasa365 panels
* Emooluxr systems
* Casasicura alarms
* Other Meian/Focus clones

## Features

* **Arm home** - Set home/stay mode
* **Arm away** - Set away mode  
* **Disarm** - Disarm the system
* **Zone monitoring** - Real-time status (ok/problem, open, alarm, bypass, fault, low battery, signal loss)
* **Home Assistant MQTT Discovery** - Automatic entity creation
* **Multi-area support** - Handle multiple alarm areas
* **Zone customization** - Configure specific zones with custom device classes

> **Note:** To obtain 'open' property in real-time, enable "DoorDetect" ("Ispezione sensori porta" in Italian panels) in your alarm web panel options (`http://192.0.2.x/Option.htm`).

## Basic Configuration

Configure your alarm system connection and MQTT broker:

```yaml
name: "My Alarm System" # Optional custom name
server:
  host: 192.0.2.10       # Alarm panel IP address
  port: 18034            # Default TCP port
  username: admin        # Panel username
  password: password     # Panel password
  zones:                 # Zones to monitor (array format)
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    # Add more zones as needed (up to 40)
  polling_status: 5000   # Status polling interval (milliseconds)
  features:              # Which entity groups to publish
    - armDisarm
    - sensors
    - events
    - bypass
    - zoneNames
    - zoneId             # Zone ID sensor + id->name directory (see below)
    - diagnostics        # Bridge health sensors (see below)
  polling_diagnostics: 60000  # How often the health payload is published (ms)

mqtt:
  host: 192.0.2.20       # MQTT broker IP
  port: 1883             # MQTT broker port
  username: admin        # MQTT username
  password: password     # MQTT password
  clientId: ialarm-mqtt  # MQTT client ID
  cache: 5m              # Send updates only on change or every 5 minutes
  retain: true           # Use MQTT retain flag

hadiscovery:
  alarm_qos: 2           # QoS for alarm topics
  sensors_qos: 0         # QoS for sensor topics
  code: "1234"           # Optional: 4-digit HA frontend code
  zoneName: "Zone"       # Zone name prefix
  supportedFeatures:     # Arm modes shown by the HA alarm panel (disarm is always available)
    - arm_home
    - arm_away

# Advanced zone configuration (optional)
zones:
  - number: 39
    contactType: NO      # NO=normally open, NC=normally closed
    device_class: moisture # HA device class (door, window, motion, etc.)
    statusProperty: open # Property to monitor (fault, open, alarm, etc.)
```

## Advanced Configuration

### Home Assistant Frontend Code

Set a 4-digit code to arm/disarm via HA frontend:

```yaml
hadiscovery:
  code: "1234"
```

### Custom Zone Configuration

Configure specific zones with custom behavior:

```yaml
zones:
  - number: 1
    contactType: NC
    device_class: door
    statusProperty: fault
  - number: 2
    contactType: NO
    device_class: moisture
    statusProperty: open
```

**Device Classes:** Use any [Home Assistant device class](https://www.home-assistant.io/integrations/binary_sensor/#device-class) like:
- `door`, `window`, `garage_door`
- `motion`, `occupancy`
- `smoke`, `gas`, `safety`
- `moisture`, `problem`

### The remaining options

The ones not covered elsewhere in this README:

| Option | Default | What it does |
|--------|---------|--------------|
| `verbose` | `false` | Debug logging. Turn it on to get back the details a normal start no longer prints — the zone dump, the discovery internals, the cache bookkeeping — then turn it off again, because it is a lot of output. |
| `server.showUnnamedZones` | `true` | Whether zones with no name on the panel still get entities. Zones the panel marks as disabled are skipped either way. |
| `server.delay` | `200` | Milliseconds the bridge waits before sending a command when the connection is busy. Raise it only if the panel drops requests. |
| `events.icon` / `bypass.icon` | `mdi:message-alert` / `mdi:lock-open` | Icons for the "last event" sensor and the bypass switches. Any `mdi:` icon. |
| `mqtt.tls` | `false` | Connect to the broker with `mqtts://` (TLS) instead of plaintext `mqtt://`, so the broker credentials are not sent in the clear. The panel link itself stays plaintext TCP (hardware limitation). |
| `mqtt.rejectUnauthorized` | `true` | TLS certificate verification. Set to `false` only for a broker with a self-signed certificate you cannot install as a CA. |
| `diagnostics.exposeNetworkInfo` | `false` | Also publish the panel/broker `host:port` pairs and error stack traces to the MQTT topics. Off by default, so internal network details stay off the broker. |

### Features list

The `server.features` option controls which groups of entities the add-on publishes.
All are enabled by default. Remove any you don't want.

| Feature | What it does |
|---------|--------------|
| `armDisarm` | The `alarm_control_panel` entity (arm/disarm) and the "cancel triggered" switch |
| `sensors` | Per-zone binary sensors: state/fault, alarm, battery, connectivity |
| `events` | The "last event" sensor (requires panel push events) |
| `bypass` | Per-zone bypass switches |
| `zoneNames` | Fetch real zone names from the panel (`GetZone`); if disabled, generic names are used |
| `zoneId` | Per-zone **Zone ID** diagnostic sensor + global **zone directory** sensor (see below) |
| `diagnostics` | Bridge health sensors: link status, last successful poll, error counters (see below) |

```yaml
server:
  features:
    - armDisarm
    - sensors
    - events
    - bypass
    - zoneNames
    - zoneId
    - diagnostics
```

### Arm modes (supported_features)

By default Home Assistant shows every arm button (Home, Away, Night, Vacation, Custom bypass).
This add-on only implements Home and Away, so it advertises just those via `supportedFeatures`.
Override it to expose more/fewer buttons (allowed values: `arm_home`, `arm_away`, `arm_night`,
`arm_vacation`, `arm_custom_bypass`, `trigger`). Disarm is always available.

```yaml
hadiscovery:
  supportedFeatures:
    - arm_home
    - arm_away
```

### Zone ID indicators (`zoneId` feature)

Add `zoneId` to the `features` list to map a panel zone number to a room in HA:

- **Per-zone Zone ID sensor** — a diagnostic sensor on each zone device showing the panel zone
  id (e.g. `6`). Useful when the panel/app reports "zone 6 open" and you want to know the room.
- **Zone directory sensor** — a diagnostic sensor on the alarm device whose state is the number
  of zones and whose attributes contain the full `id → name` map. Published (retained) to
  `{prefix}/zones/directory`. Ideal for automations, e.g. notifying which open zone is blocking
  arming.

```yaml
server:
  features:
    - armDisarm
    - sensors
    - events
    - bypass
    - zoneNames
    - zoneId
```

These entities are additive and reuse data already on MQTT — enabling/disabling the feature
does not affect your other entities or their manual renames.

These sensors ship with clean default entity IDs, e.g. `sensor.<zone>_ialarm_id_zona` and
`sensor.ialarm_zone_directory`. Home Assistant only applies a default entity ID when an entity
is **first created**, so if you enabled `zoneId` on an earlier version and got long auto-generated
IDs, delete those entities (or their device) once — they will be recreated with the clean IDs on
the next discovery.

### Bridge diagnostics (`diagnostics` feature)

Add `diagnostics` to the `features` list to see the health of the bridge itself in Home
Assistant instead of in the add-on log. Four diagnostic sensors appear on the alarm device,
all fed by one retained payload on `{prefix}/alarm/diagnostics`:

| Entity | State | Use it for |
|--------|-------|-----------|
| `sensor.ialarm_diagnostics` | `ok`, `degraded`, `starting`, `offline` | Dashboard badge; its attributes hold the whole payload (panel status, uptime, counters, `lastError`, `lastErrorAt`, `zonesLoaded`, `reconnectAttempts`, `nextReconnectAt`, `lastDiscoveryAt`, `lastUpdated`) |
| `sensor.ialarm_last_poll` | timestamp of the last successful read | "no successful read for 5 minutes → notify me" |
| `sensor.ialarm_connection_errors` | count since start | spotting a flaky panel or network |
| `sensor.ialarm_panel_disconnections` | count since start | the same, at the TCP level |

`degraded` means the panel link is up but the last successful read is older than three polling
intervals (at least 30 s); `offline` means the TCP connection to the panel is down.

```yaml
server:
  features:
    - armDisarm
    - sensors
    - events
    - bypass
    - zoneNames
    - zoneId
    - diagnostics
  polling_diagnostics: 60000
```

**Keep them out of the recorder.** `sensor.ialarm_last_poll` is a timestamp that changes on
every publish, so at the default 60s it writes about 1440 entries a day, and the same goes for
the attributes of `sensor.ialarm_diagnostics`. That buries the real events in the logbook, which
is exactly where you look when hunting a low battery. Exclude the two that keep moving, and keep
the counters, which change rarely and are worth a history:

```yaml
# configuration.yaml
recorder:
  exclude:
    entities:
      - sensor.ialarm_last_poll
      - sensor.ialarm_diagnostics
```

Nothing is lost: the current values stay visible and usable, and an automation triggering on
`sensor.ialarm_diagnostics` with a `for:` still works, because that is evaluated on the live
state and not on the recorder. Raising `server.polling_diagnostics` reduces the volume too, but
does not change the nature of it.

Two deliberate choices worth knowing:

- The payload is published on **its own timer** (`server.polling_diagnostics`, default 60 s),
  plus immediately on connect, disconnect, error and discovery. Publishing it at the
  status-polling rate would write to the Home Assistant recorder every few seconds.
- These four entities carry **no availability topic**. Availability goes offline exactly when
  the panel link drops — which is when you want to read the error that caused it. Check the
  `lastUpdated` attribute to know how fresh the values are.

Like the zone ID sensors these are additive: enabling or disabling the feature does not affect
any other entity, unique ID or manual rename.

### Discovery on restart (`resetOnStart`)

At every start the add-on publishes the discovery configuration of its entities. Up to version
1.3.0 it first published an **empty** payload to all those topics, which makes Home Assistant
delete the entities and then recreate them a moment later. Two consequences:

- every sensor showed `unavailable → unknown → <value>` on each restart, leaving a gap in its
  history;
- an automation triggering on an explicit `from:` (for example `from: 'off'` `to: 'on'`) missed
  any change that happened across the restart, because the transition it saw started from
  `unknown`.

Since 1.4.0 the configs are published directly and Home Assistant updates the entities in
place. Nothing is deleted, the history is continuous, and the entities appear immediately
instead of after the 5-second pause that existed only to let HA process the cleanup.

The cleanup is still available when you actually want it:

- the **Discovery Reset** switch (or any payload on `{prefix}/alarm/discovery`) clears every
  config and republishes — use it after turning a feature off, to remove the entities it left
  behind;
- with discovery disabled in the configuration the cleanup runs anyway, since removing the
  entities is the whole point.

To go back to the old behaviour:

```yaml
hadiscovery:
  resetOnStart: true
```

Your manual renames are safe either way: Home Assistant keys them to `unique_id`, which none of
this changes.

## 🔗 Documentation & Support

- **Configuration:** see this README (fork-specific options) and the [`CHANGELOG.md`](CHANGELOG.md)
- **Enhanced Source Code:** https://github.com/Stinocon/ialarm-mqtt
- **Add-on Repository:** https://github.com/Stinocon/addons
- **Original project (general reference):** https://github.com/maxill1/ialarm-mqtt — including its [Configuration](https://github.com/maxill1/ialarm-mqtt/wiki/Configuration) and [Troubleshooting](https://github.com/maxill1/ialarm-mqtt/wiki/Troubleshooting) wiki pages (these predate this fork's enhancements)

**Where to report what:** problems installing, configuring or starting the add-on go to
[this repository's issues](https://github.com/Stinocon/addons/issues); problems with entities,
MQTT discovery or panel communication go to
[Stinocon/ialarm-mqtt](https://github.com/Stinocon/ialarm-mqtt/issues).

## Important Notes

- **TCP Implementation:** Since version 2.0, this addon uses TCP implementation. Ensure port is set to `18034` (not `80`)
- **Zone Limit:** Maximum 40 zones supported per alarm panel
- **Enhanced Features:** This version provides clean entity naming and bug fixes over the original
- **Version Alignment:** Addon versions are aligned with the underlying ialarm-mqtt library

## Migration from Original

If migrating from the original addon:

1. **Single connection:** The iAlarm central unit allows only one connection at a time
2. **Replace original:** Stop the original addon before starting this enhanced version
3. **Configuration compatibility:** Same configuration format with enhanced branding defaults
4. **Clean entities:** This version will generate clean entity names without ugly suffixes

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for detailed version history and recent improvements.

## Licence

The packaging in this directory — `config.yaml`, `Dockerfile`, `build.yaml`, `rootfs/`, the
documentation and the artwork — is original work under the repository's
[`LICENSE`](../LICENSE), MIT.

The application it installs is not: [Stinocon/ialarm-mqtt](https://github.com/Stinocon/ialarm-mqtt),
a fork of [maxill1/ialarm-mqtt](https://github.com/maxill1/ialarm-mqtt), **MIT © 2019 Luca
Mazzilli**. That notice ships with every image built here, because MIT requires it to travel
with the software. Full detail in [`NOTICE.md`](../NOTICE.md).