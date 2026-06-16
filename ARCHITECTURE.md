# Mothbox Firmware — Architecture & Control Flow

A map of how the Mothbox firmware works, so we have a shared reference when
changing how events are triggered (e.g. coordinating the UV attractor with the
photo flash).

This describes the **DIY (v4.x)** code paths in `Mothbox_DIY/`. The **Pro (v5.x)**
code in `Mothbox_Pro/` follows the same lifecycle but drives the lights through
MOSFET switch channels plus a `12vOn.py`/`12vOff.py` helper instead of the 3-channel
relay board. Differences are called out where they matter.

> **Scope note:** Two important pieces live in the **OS image, not this repo**:
> (1) whatever autostarts `Scheduler.py` at boot, and (2) the **cron lines** that
> run `TakePhoto.py`, `Attract_On.py`, and `Attract_Off.py` during a session.
> Everything below about cron timing is inferred from how the scripts behave; the
> actual schedule is baked into the device image.

---

## 1. The big picture

A Mothbox spends almost all of its life **powered off** to save battery. A
real-time-clock (RTC) wake alarm boots it for a scheduled session (typically at
night). On boot, `Scheduler.py` is the brain: it figures out the mode, sets the
*next* wake alarm immediately (so a crash can't strand the box), and then either
shuts back down or stays awake for the session. While awake, **cron** fires the
per-minute work — taking photos — and the attractor lights run on their own
cron lines.

```mermaid
flowchart TD
    A["Powered OFF<br/>(RTC wake alarm armed)"] -->|alarm fires / power applied| B[Pi boots]
    B --> C[Scheduler.py runs at boot]
    C --> D[["Create BOOT_LOCK<br/>/run/boot_script_running<br/>(blocks cron scripts)"]]
    D --> E[Arm NEXT wake alarm immediately]
    E --> F{Determine MODE<br/>from switches}
    F -->|OFF| G[Fast shutdown]
    F -->|ACTIVE but outside<br/>schedule window| H[STANDBY → fast shutdown]
    F -->|DEBUG / PARTY| I[Stay awake forever<br/>cron OFF, wifi/GUI on]
    F -->|ACTIVE in window| J[Run session]
    G --> A
    H --> A
    J --> K[[Remove BOOT_LOCK<br/>cron scripts now allowed]]
    K --> L[schedule_shutdown loop<br/>waits 'runtime' minutes]
    L --> M[run_shutdown_pi5:<br/>re-arm wake, update display, halt]
    M --> A

    subgraph cron["While awake — cron (image-side)"]
        N["every minute: TakePhoto.py"]
        O["session boundaries: Attract_On.py / Attract_Off.py"]
    end
    K -.enables.-> cron
```

---

## 2. Hardware components

| Component | How it's driven | Notes |
|-----------|-----------------|-------|
| **UV attractor light** | Relay Ch1 / **GPIO 26** (active-LOW) | The bright UV that draws moths in. *This is the light we want OFF during a photo.* |
| **Flash (ring) lights** | Relay Ch2 / **GPIO 20** (active-LOW) | Even white light for the actual exposure. |
| **5V power converter** | Relay Ch3 / **GPIO 21** (active-LOW) | Regulator the flash depends on. Bundled into `Attract_On`/`Attract_Off` today. |
| **Camera** | `picamera2` / `libcamera` | 64MP Arducam. Full res 9248×6944 on Pi5. |
| **RTC wake alarm** | `/sys/class/rtc/rtc0/wakealarm` | Pi5 powers off on halt and wakes at the epoch written here. |
| **EEPROM** | `rpi-eeprom-config` | Pi5 needs `POWER_OFF_ON_HALT=1`, `WAKE_ON_GPIO=0`. Scheduler enforces this. |
| **Mode switches** | GPIO inputs (pull-up, grounded = active) | DIY: OFF=GPIO 16, DEBUG=GPIO 12. |
| **e-Paper display** | `UpdateDisplay.py` (Waveshare) | Status screen, updated at boot and before shutdown. |
| **GPS / sensors** | `GPS.py`, `Diagnostics.py` | Optional; logged at boot. |
| **PiJuice (Pi4 only)** | `pijuice` | Legacy wake source. Pi4 is no longer fully supported. |

Source of truth for the relay map: `Mothbox_DIY/scripts/Relay_Module.py:3-5`.

```
GPIO 26 → Relay_Ch1 → Optional UV light   (attractor)
GPIO 20 → Relay_Ch2 → Flash lights
GPIO 21 → Relay_Ch3 → 5V power converter  (regulator the flash needs)
```

---

## 3. State lives in control files, not memory

Because the system is really a chain of short-lived scripts spawned by cron,
**all shared state is files on the boot partition.** Scripts coordinate by
reading/writing these (always via atomic write-then-rename).

```
/boot/firmware/mothbox_custom/
├── mothbox_settings.csv        # USER-EDITABLE: schedule, name, timezone, battery, photo_interval
├── camera_settings.csv         # USER-EDITABLE: exposure, focus, HDR, file type, flip
└── system/
    ├── default_settings.txt
    └── controls/               # SYSTEM-OWNED runtime state, one key=value file each
        ├── mode.txt            # OFF | ACTIVE | STANDBY | DEBUG | PARTY
        ├── switches.txt        # snapshot of physical switches
        ├── name.txt            # generated/!manual device name
        ├── timezone.txt, utc.txt
        ├── nextwake.txt        # epoch of next armed wake
        ├── minutes/hours/weekdays/runtime.txt   # active schedule
        ├── photo_interval.txt  # minutes between photos
        ├── last_photo_time.txt # for interval gating
        ├── shutdown_enabled.txt
        ├── lastcalibration.txt, aflensposition.txt, exposuretime.txt, autogain.txt
        └── safetygb.txt        # min free GB before photos stop

/run/boot_script_running        # BOOT_LOCK — exists while Scheduler is still booting
/run/capture_in_progress        # (proposed) lock during a photo capture
```

The **BOOT_LOCK** is the key coordination primitive: `Scheduler.py` creates it
first thing (`Scheduler.py:21-25`), and `TakePhoto.py` / `Attract_On.py` exit
immediately if they see it (`TakePhoto.py:26-29`). This stops cron-spawned scripts
from fighting the Scheduler during the sensitive boot window.

---

## 4. Modes

Set from the physical switches by `GetConfigSwitches.py`, then refined in
`Scheduler.py`'s mode logic.

| Mode | Trigger | Behavior |
|------|---------|----------|
| **OFF** | Active switch off | Re-arm wake, fast shutdown (for charging). |
| **ACTIVE** | Active on, inside schedule window | Run a session: cron takes photos, shut down after `runtime`. |
| **STANDBY** | Active on, *outside* window | Re-arm wake, shut down now; wake again at session time. |
| **DEBUG** | Debug + Active on | Stay awake indefinitely, **cron stopped**, lights off, wifi + GUI on. |
| **PARTY** | Debug + Active + C1 | DEBUG plus a light-cycling routine (`Party.py`). |
| **HI_POW / QR_PROG** | (planned) | Currently remapped to ACTIVE. |

> DIY note: `GetConfigSwitches.py` only writes `Active` and `Debug`. The C1/U1/HI
> switches that `Scheduler.py` reads default to 0 on DIY, so PARTY/switch-schedule
> paths are effectively Pro-only on current DIY hardware.

---

## 5. The photo capture sequence (where the attractor problem lives)

`TakePhoto.py` is run by cron every minute during a session. Its guards and the
flash/attractor sequence:

```mermaid
sequenceDiagram
    participant Cron
    participant TP as TakePhoto.py
    participant Cam as picamera2
    participant Relays as Relay board

    Cron->>TP: run (every minute)
    TP->>TP: BOOT_LOCK present? → exit
    TP->>TP: mode OFF/STANDBY? → exit
    TP->>TP: photo due? (photo_interval vs last_photo_time)
    TP->>TP: enough disk free? (safetygb)
    TP->>Cam: load settings, maybe autocalibrate, configure

    loop each HDR frame (usually 1)
        TP->>Cam: set ExposureTime
        Note over TP,Relays: flashOn()
        TP->>Relays: Attract_On.py  → UV ON (Ch1), converter ON (Ch3)
        TP->>Relays: Flash_On.py    → flash ON (Ch2)
        TP->>Cam: capture_request()  ← UV is ON here ⚠️
        Note over TP,Relays: flashOff()
        TP->>Relays: Flash_Off.py   → flash OFF (Ch2)
        TP->>Relays: Attract_On.py  → UV ON again ("keep regulator on")
        TP->>TP: save image + EXIF
    end
    TP->>TP: record_photo_taken()
```

**The core issue.** `flashOn()` (`TakePhoto.py:219-221`) calls `Attract_On.py`,
which drives the UV (Ch1) **on** at the exact moment of capture, polluting
exposure and white balance. We can't simply "turn the attractor off" with the
existing scripts because `Attract_On`/`Attract_Off` bundle the **UV light (Ch1)**
and the **5V converter (Ch3)** together — and the flash needs the converter. That
bundling, plus the fact that the attractor is *also* owned by independent cron
lines, is what makes this awkward today.

```mermaid
flowchart LR
    subgraph owners["Two independent owners of one relay board"]
        direction TB
        C1["cron: Attract_On / Attract_Off<br/>(session-level UV on/off)"]
        C2["cron: TakePhoto.py every minute<br/>(re-asserts Attract_On at capture)"]
    end
    C1 --> R[("Relay board<br/>Ch1 UV / Ch2 Flash / Ch3 Converter")]
    C2 --> R
    R --> UV["UV stays ON during the exposure ⚠️"]
```

The fix direction (see the brainstorm): add a primitive that toggles **only Ch1
(UV)** without touching Ch3 (converter), drop UV for the exposure instant inside
`TakePhoto.py`, and optionally guard with a `/run/capture_in_progress` lock so a
stray `Attract_On` cron tick can't turn UV back on mid-shot. Longer term, give the
relays a single owner (one long-running session loop, or a small relay-broker
daemon) instead of multiple cron-spawned processes.

---

## 6. Script reference

| Script | Role |
|--------|------|
| `Scheduler.py` | Boot brain: EEPROM, time/timezone, name, mode, schedule, arm wake, shutdown loop. |
| `TakePhoto.py` | Per-minute capture: guards, autocalibrate, flash/attractor sequence, save. |
| `Attract_On.py` / `Attract_Off.py` | Turn UV + converter on/off (bundled). |
| `Flash_On.py` / `Flash_Off.py` | Toggle flash (Ch2) only. |
| `GetConfigSwitches.py` | Read physical switches → `switches.txt`. |
| `DebugMode.py` | Stop cron, UV off, keep wifi/Pi on (for hands-on debugging). |
| `StartCron.py` / `StopCron.py` | Start/stop the cron service. |
| `StopScheduledShutdown.py` | Flip `shutdown_enabled` off (keep box awake). |
| `GPS.py`, `Diagnostics.py`, `Measure_Power.py` | Sensor logging. |
| `UpdateDisplay.py` | e-Paper status screen. |
| `Backup_Files.py` | Copy photos to USB. |
| `TimezoneUpdater.py`, `SetTimeandDate.py` | Time correctness. |

---

## 7. Session timeline (one night)

```mermaid
gantt
    title One Mothbox session
    dateFormat HH:mm
    axisFormat %H:%M
    section Power
    Asleep (armed)      :done, a1, 00:00, 19:00
    Boot + Scheduler    :active, a2, 19:00, 2m
    Active session      :a3, after a2, 58m
    Re-arm + shutdown   :a4, after a3, 2m
    Asleep (armed)      :done, a5, after a4, 60m
    section Cron (during Active)
    Attract_On          :b1, 19:02, 1m
    Photos every minute :b2, after b1, 56m
    Attract_Off         :b3, 19:59, 1m
```

*(Illustrative times — real schedule comes from `mothbox_settings.csv` /
switches and the image's cron lines.)*
