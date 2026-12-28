# Google Maps / Waze guidance on the PSA instrument cluster

Bring turn-by-turn guidance from a phone (Google Maps, Waze, via Android Auto) to the colour matrix display between the dials of PSA cars — the same display the factory TomTom navigation already drives.

> **Status: research / design.** There is no original code and no hardware tests yet. The CAN frames below come from public documentation; none has been sent to a real cluster. The building blocks to reuse and a root method for the target head unit have been identified (see "Existing work to reuse" and "Root").

## Why

With Android Auto active, the centre screen shows the phone's route, but the instrument cluster stops showing guidance. The driver has to look away from the road, toward the middle of the car.

The cluster already knows how to draw arrows, roundabouts, distances and a compass — the factory navigation feeds them over CAN. What is missing is something that feeds the cluster from the phone instead.

No confirmed solution exists for this combination (needle cluster + NAC Wave 2). Separate pieces already exist (see below) but have not been joined for this case.

## How it works

```
Today:   TomTom (inside NAC)     -> CAN -> cluster draws the arrow
Goal:    Maps (Android Auto)     -> translator -> CAN -> cluster draws the arrow
```

- **NAC:** Linux head unit with a Qt/QML interface. Qt 5.5 is confirmed by other projects on Wave 4 firmware; not verified on Wave 2.
- **Cluster:** a separate ECU. Its firmware language is unknown; C or C++ is only the most likely guess.

The key principle, confirmed on the bench by observation: **the NAC computes, the cluster draws.** The centre screen and the cluster are display panels that receive data. Everything that is decided, guidance included, leaves the NAC over CAN.

## The chain has three links

```
[1] Android Auto -> NAC       read the maneuver inside the NAC
[2] NAC -> cluster            send frame 0x3A1 / 0x169, cluster draws
[3] the glue                  translate [1] into [2]
```

- **Link [1] already exists** in open source (see "Existing work to reuse").
- **Link [2]** is what you test with a NAC + cluster (or just an ESP32 + cluster).
- **Link [3]** is what this project has to write. It is the original contribution.

**Important:** a stock NAC does **not** do the whole chain by itself. Connecting the NAC to the cluster and starting Android Auto will not put the arrow on the cluster, because that translation does not exist on Wave 2. That translation is exactly what this project creates. The NAC + cluster is the development rig, not a ready-made solution.

## Reference vehicle

| Item | Value |
|---|---|
| Model | Peugeot 308 II (T9) GT, petrol, facelift (phase 2) |
| Cluster | Analogue needles with a central colour matrix display |
| Head unit | NAC (Continental), factory TomTom navigation |
| NAC firmware | 21.08.90.52_NAC-r0 (Wave 2) |
| Maps | 28.0.0-r0 |
| Phone | Android, with Android Auto |

The NAC, the screen, the CD reader and the cluster are **separate modules**. The screen links to the NAC by an LVDS cable that carries video, CAN and power. This makes bench work easier: the NAC and the cluster can be studied on their own.

## Observations from testing

| Situation | Centre screen | Cluster |
|---|---|---|
| TomTom, no route | "Area not mapped" | Compass + "Area not mapped" |
| TomTom, calculating | - | "Calculating..." |
| TomTom, route active | Arrow, distance, road | Direction arrow + "Area not mapped" |
| Google Maps via Android Auto | Right turn in 1.4 km | Only "Area not mapped", no arrow, no compass |

Conclusions:

1. The NAC does **not** forward Android Auto guidance to the cluster.
2. When Android Auto takes a route, the factory TomTom guidance turns off. So there is no competition between two routes for the cluster.
3. The cluster writes its own text. The same message appears with different wording on the two screens, and the CAN documentation shows it is a single bit.

## CAN frames

Source: [PSA-RE](https://github.com/prototux/PSA-RE), folder `buses/AEE2010.full/LS.INFO-DIV`.

- **Bus:** INFO-DIV (infotainment), CAN at 125 kbit/s
- **Architecture of the 2017–2021 cars:** `AEE2010.ev`, which inherits the frames from `AEE2010.full`. PSA-RE marks this variant as partial.
- **Notation:** `byte.bit`, bytes numbered from 1, bits from 7 (most significant) to 0.

| ID | Type | Content |
|---|---|---|
| `0x3A1` | CAN, 7 bytes | Maneuver, distance, roundabout drawing, compass |
| `0x169` | CAN, 8 bytes | Navigation state, next maneuver, arrival |
| `0x229` | Multi-frame (ISO-TP), flow control `0x269` | Street name, mapped-area flag, lanes |
| `0x0A9` | Multi-frame (ISO-TP), flow control `0x0E9` | Second set of navigation data |

`0x3A1` and `0x169` are sent every 1000 ms and on change. `0x229` and `0x0A9` have more than one documented layout, so the one this cluster uses must be found.

### 0x3A1: maneuver and compass

| Bits | Field |
|---|---|
| 1.5 | 1 = guidance in progress, 0 = end of setpoint |
| 1.4-1.0 | Distance to the maneuver (table below) |
| 2.7-2.0 | 8 segments of the approach bar |
| 3.7-6.2 | 15 roundabout segments, 2 bits each |
| 6.1 | Roundabout mask |
| 7.5-7.0 | Pictogram (table below) |

Each roundabout segment: `0` off, `1` road, `2` arrow, `3` no entry.

**Pictograms**

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `01` | Fork left | `0E` | Compass: NE |
| `02` | Fork right | `0F` | Compass: NNE |
| `03` | U-turn left | `10` | Compass: N |
| `04` | U-turn right | `11` | Compass: NNW |
| `05` | U-turn at roundabout | `12` | Compass: NW |
| `06` | Turn left | `13` | Compass: WNW |
| `07` | Turn right | `14` | Compass: W |
| `08` | Compass: S | `15` | Compass: WSW |
| `09` | Compass: SSE | `16` | Compass: SW |
| `0A` | Compass: SE | `17` | Compass: SSW |
| `0B` | Compass: ESE (*) | `18` | Checkered flag |
| `0C` | Compass: E | `19` | Stage flag |
| `0D` | Compass: ENE | | |

(*) PSA-RE repeats "south-south-east" at `09` and `0B`. By the sequence, `0B` is likely east-south-east. To be confirmed.

**Distances**

| Code | Distance | Code | Distance | Code | Distance |
|---|---|---|---|---|---|
| `00`–`0A` | 0 to 100 m, in 10 m steps | `10` | 400 m | `16` | 1.6 km |
| `0B` | 150 m | `11` | 600 m | `17` | 1.8 km |
| `0C` | 200 m | `12` | 800 m | `18` | 2.0 km |
| `0D` | 250 m | `13` | 1 km | `19` | 2.2 km |
| `0E` | 300 m | `14` | 1.2 km | `1A` | 2.4 km |
| `0F` | 350 m | `15` | 1.4 km | | |

**Theoretical example, untested: "turn right in 1.4 km"**

```
Byte 1 = 0x20 (guidance in progress) + 0x15 (1.4 km) = 0x35
Byte 7 = 0x07 (turn right)

0x3A1  35 00 00 00 00 00 07
```

`0x169` with navigation active may also be required.

### 0x169: navigation state

| Bits | Field |
|---|---|
| 1.7 | 1 = navigation active |
| 1.6 | 1 = route being calculated |
| 1.5-1.0 | Next-maneuver pictogram |
| 2.5-3.0 | Vehicle altitude (value - 999 m) |
| 4.7 | Show arrival flag |
| 4.6 | Show arrival time |
| 4.5-5.0 | Distance to destination |
| 6.7-7.3 | Distance to next maneuver |
| 7.2-8.6 | Arrival hour |
| 8.5-8.0 | Arrival minute |

### 0x229: street name and mapped-area flag

When bits 1.7-1.6 = `2` (street name):

| Bits | Field |
|---|---|
| 1.0 | 0 = area not mapped, 1 = area mapped |
| 2.7 onward | Street name, up to 72 bytes |

### 0x0B6: speed and rpm

From notes on the earlier 308 (T7) cluster, which state the same IDs on the T9. To be confirmed.

| Bytes | Field | Scale |
|---|---|---|
| 1-2 | RPM | 0.125 rpm per bit |
| 3-4 | Speed | 0.01 km/h per bit |

Example: 3000 rpm and 100 km/h start with `5D C0 27 10`.

## Architecture and portability

The goal is a project that is not tied to one car version but works across PSA models. The groundwork helps: the navigation frames belong to the **AEE2010** architecture, shared by many PSA cars (208, 2008, 308, 3008, 5008, C4, DS...). The cluster-facing protocol is already close to universal. The design keeps the common parts separate from the parts that vary.

**What is common vs. what varies**

| Common across many PSA (AEE2010) | Varies per car |
|---|---|
| The navigation frames | Cluster type (needle + matrix, Cirocco, Visteon digital) |
| Pictogram and distance meanings | NAC firmware version / wave (root method, file paths) |
| The INFO-DIV bus | Transport (inside the NAC, or external ESP32) |

**Layered design, with the car-specific parts in config, not code**

```
[Source]     read maneuvers   -> Android Auto (CarPlay later)
[Core]       neutral model    -> "turn right, 1.4 km, roundabout exit 2"
[Output]     encoder          -> CAN frames, per cluster family
[Transport]  put on the bus   -> inside the NAC, or ESP32
```

The core does not know which car it is. To support another model you add a **profile** (frame IDs, pictogram map, cluster type) without touching the rest. The program selects the profile from the firmware version or the car's telecoding, or the user chooses it.

**Reuse what is already multi-car**

- **PSA-RE** holds the frames for several PSA cars in machine-readable YAML; encoders/decoders can be generated from it. New findings can be contributed back.
- The maneuver-reading projects below already work on several models; the "Source" layer can build on them.

**Be realistic about "all PSA"**

You can only confirm what you can test; no one validates every PSA car alone. What makes a project standard is not promising everything, but:

1. A **compatibility table** with "tested / reported working".
2. **Profiles that are easy to add**, so others contribute their car.
3. An honest progression: **v1** the reference car → **v2** AEE2010 PSA cars with the same cluster family (many share the matrix cluster) → **v3** other cluster families, via new profiles.

Other architectures (older AEE2004, or 2021+ cars with CAN-FD) are a separate effort, because the base changes.

## Existing work to reuse

Research showed that the hard part — reading the Android Auto maneuvers — is already done in open source. What is missing is joining it to the needle cluster on Wave 2.

- **[psa-nac-toolbox](https://github.com/morcibacsi/psa-nac-toolbox):** the "Android Auto turns" app receives the next maneuver from Android Auto and can show it on the cluster display. This is the translator that was missing. **But** it was built for firmware 42.01.72.32 and 44.07.05.22 (not Wave 2), and it depends on the cluster. It also includes CAN tools (watch the frames the NAC sees), firmware backup with SHA-256, and several jailbreak methods.
- **[AARE](https://github.com/poodle64/AARE):** a reimplementation of the phone side of Android Auto; the next turn from Google Maps and Waze shows on the cluster. Useful reference for the "Source" layer.
- **[nac_unchained](https://github.com/Omelnyk55/nac_unchained):** has the famous "Google Maps on the cluster" (feature 06), **but it does not apply here**: it warns NOT to install on Wave 2 (risk of bricking) and is only for the Cirocco and Visteon digital clusters, which use a video image, not the needle cluster.

The key difference: the needle cluster receives icon + distance (frames `0x3A1` / `0x169`), not an image. So the right approach is the "Android Auto turns" one (data), not the nac_unchained one (video).

## Root

Needed only for the in-NAC path (the daily-use goal). Root on firmware 21.08.90.52 is confirmed by third parties.

- **[open-my-nac](https://github.com/ludwig-v/open-my-nac):** jailbreak with an ESP32-S3 plugged into USB; gives root and SSH, no soldering. Version 1.5.16 added Wave 2 support with automatic generation detection.
- **[psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks):** mods tested on exactly 21.08.90.52, requiring root SSH. Proof that root works on this version. A good safety model: userspace only, backs up each change, has a `revert.sh`.

**Risks of root** (the NAC does not control driving, but it sends requests to other ECUs):

- Most likely: the NAC reboots, freezes or slows down.
- Worst case: the NAC does not boot again (loss of radio, navigation, Android Auto, reversing camera, and climate control on the screen).
- The NAC sends frame `0x329` with requests to turn off traction control (ASR), lane keeping and automated parking. The program must only be able to send the navigation frames, nothing else.
- Engine, brakes and steering do not depend on the NAC.
- open-my-nac leaves an SSH server with no password. Set a password or key-only access, and close the access when done.
- Do not touch the bootloader or kernel (signed; can brick the unit). NAND flash ages: limit writes.
- Do everything first on a spare Wave 2 NAC on the bench. Back up before any change, and keep power stable during writes.

Projects tested only on Wave 4 (e.g. nac_unchained features) **must not be installed on a Wave 2 unit.**

## Bench setup

With a NAC + cluster you have the development rig, not a plug-and-play simulation. You also need a device that plays the role of the car (the BSI) to wake the modules and keep the bus alive (ignition on, speed, network-management frames); without it the modules may not boot cleanly.

Recommended order, cheapest and safest first:

1. **ESP32 + cluster (no NAC):** prove link [2] on its own. The ESP32 plays the NAC and sends `0x3A1`. If the arrow appears, the most uncertain part is validated for little money. **Decision point:** if the cluster does not draw the arrow from external frames, the project stops here, with little spent.
2. **NAC + cluster + root:** run your code inside the NAC that sends the same frames to the cluster.
3. **Add the phone:** the translator reads the Android Auto maneuvers and sends the frames. Now the full chain.

**Hardware (bench)**

| Item | Notes |
|---|---|
| Used cluster, same family as the target (needle + colour matrix) | A petrol GT-trim cluster is a good match: colour display and the petrol rev range. Confirm it has the colour display, and compare its reference with the target cluster's before buying. |
| Arduino/ESP32 with a CAN transceiver | For both the "car/BSI simulator" and the frame sender |
| 12 V supply with current limit, or a fuse | - |

Wiring reported by another 308 T9 cluster project (the author warns pins may differ per model): pin 1 CAN-H, pin 2 CAN-L, pin 7 12 V, pin 9 ground. **Check on the board before connecting.** Swapping 12 V with CAN can destroy the cluster.

## Safety

- Do not send frames onto the CAN bus of a car in use. Tests are done on the bench.
- Do not connect the bench cluster to a car: there are reports that the cluster and the BSI compare mileage and both take the higher value.
- Do not change speed, warnings or the speed-limit sign.
- The arrow must disappear when the data stops. A stale instruction is worse than none.
- Rooting the NAC can brick it. Only proceed with a backup and a recovery path.

## Roadmap

- [x] Identify the cluster, head unit and version
- [x] Test Android Auto with an active route
- [x] Locate the navigation frames in the documentation
- [x] Find a root method for the target firmware
- [x] Identify existing code to reuse
- [ ] Photograph a real TomTom maneuver and roundabout
- [ ] Get the target cluster's reference and compare with the bench donor
- [ ] ESP32 + cluster: wake it and move the needles
- [ ] Show the compass
- [ ] Show "turn right in 1.4 km"
- [ ] Draw a roundabout
- [ ] Study the "Android Auto turns" code (toolbox) for reuse
- [ ] Receive Maps guidance on an ESP32
- [ ] Translate Maps maneuvers into the cluster codes
- [ ] In-NAC path: root on the bench (open-my-nac) and integrate inside the NAC
- [ ] Generalise with a config-profile per car / cluster family
- [ ] Add a compatibility table for community reports

## Open questions

1. Which frames wake this cluster?
2. Is `0x3A1` enough to show the arrow, or is `0x169` also needed?
3. Which `0x229` layout does this cluster use?
4. How are the 15 segments arranged around the roundabout?
5. Does the Wave 2 NAC receive and ignore the Android Auto maneuvers, or not request them at all?

## Before publishing

- Do not include firmware, NAC dumps, maps or other files from Peugeot, Continental or TomTom.
- Strip VIN, number plate and EXIF data from photos.
- Confirm the project license (see the License section) and keep every source's attribution.

## References

- [PSA-RE](https://github.com/prototux/PSA-RE): PSA CAN network documentation (Apache 2.0)
- [dimka-rs/PSA-RE](https://github.com/dimka-rs/PSA-RE): bench notes on the 308 T7 cluster
- [psa-nac-toolbox](https://github.com/morcibacsi/psa-nac-toolbox): NAC apps and tools (Android Auto turns, CAN tools, firmware backup, SSH)
- [AARE](https://github.com/poodle64/AARE): open reimplementation of the phone side of Android Auto, maneuvers on the cluster
- [open-my-nac](https://github.com/ludwig-v/open-my-nac): NAC root via ESP32-S3; Wave 2 since v1.5.16
- [psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks): mods tested on 21.08.90.52
- [Peugeot-308-t9-Cluster-simhub](https://github.com/naunaud84820/Peugeot-308-t9-Cluster-simhub/): 308 T9 cluster with Arduino and SimHub
- [psa-nac-emulator](https://github.com/DrumSlayers/psa-nac-emulator): NAC emulator, tested on Wave 4
- [nac_unchained](https://github.com/Omelnyk55/nac_unchained): extra NAC features; "Maps on the cluster" only for digital clusters and Wave 4 (do not install on Wave 2)
- [mib-cluster-map](https://github.com/MacsInSpace/mib-cluster-map): similar work in the VW group

## Acknowledgements

This project stands on the work of the people and communities below. **It does not copy or republish their code.** It builds on their public documentation, findings and ideas, with gratitude. The notes here make the boundary explicit so the original authors know their work is credited, not plagiarised. If any of their code is reused later, it will be kept in clearly separated modules, under that project's own license, with attribution — and this section will be updated to say exactly what was reused and from where.

- **[PSA-RE](https://github.com/prototux/PSA-RE)** (Apache-2.0) — the CAN frame documentation this project reads to understand the cluster protocol. The single most important source. Thank you for documenting the PSA networks openly.
- **[psa-nac-toolbox](https://github.com/morcibacsi/psa-nac-toolbox)** (GPL-3.0) — showed that reading Android Auto maneuvers and pushing them to the cluster is feasible, and provides CAN and backup tooling. A key reference for the "Source" layer.
- **[AARE](https://github.com/poodle64/AARE)** (see repository for license) — an open reimplementation of the phone side of Android Auto; reference for how maneuvers reach the cluster.
- **[open-my-nac](https://github.com/ludwig-v/open-my-nac)** (GPL-2.0-only) — the root method that makes the in-NAC path possible, including on Wave 2.
- **[psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks)** (see repository for license) — a safe, well-structured model for userspace mods on the exact target firmware.
- **[nac_unchained](https://github.com/Omelnyk55/nac_unchained)** (see repository for license) — prior art for "Maps on the cluster" on the digital clusters; clarified what does and does not transfer to the needle cluster.
- **[psa-nac-emulator](https://github.com/DrumSlayers/psa-nac-emulator)** (GPL-3.0-or-later) — showed how a NAC and its CAN stack can be run and studied off the car.
- **[Peugeot-308-t9-Cluster-simhub](https://github.com/naunaud84820/Peugeot-308-t9-Cluster-simhub)** (see repository for license) — bench wiring and the Arduino/SimHub approach for this cluster family.
- **[dimka-rs/PSA-RE](https://github.com/dimka-rs/PSA-RE)**, **[mib-cluster-map](https://github.com/MacsInSpace/mib-cluster-map)** and **[open-android-auto](https://github.com/mrmees/open-android-auto)** (see each repository for license) — bench notes and cross-platform references that informed the design.
- **[Tristar10/audi-tt-custom-dashboard](https://github.com/Tristar10/audi-tt-custom-dashboard)** (GPL-3.0) — a live telemetry dashboard with shift lights, shift buzzer and Haldex controls on an Audi TT 8S Virtual Cockpit. The inspiration for this project: proof that a factory cluster can be driven with custom data. Thank you.

Thanks also to the forum communities documenting PSA head units and clusters.

## License

Not chosen yet — to be set before the first public release.

Guidance for choosing:

- If this project **reuses code** from a GPL source above (for example the Android Auto reading from psa-nac-toolbox, GPL-3.0, or open-my-nac, GPL-2.0-only), the combined work must be released under a **compatible GPL license** (GPL-3.0-or-later is the safe choice). This is an obligation of those licenses, not a preference.
- If this project **contains only original code** and uses the other projects as documentation and reference (not as copied code), reading only data/specs from PSA-RE (Apache-2.0), then a permissive license such as **MIT** or **Apache-2.0** is possible.

Whatever is chosen, keep every reused source under its own license and attribution. Add a `LICENSE` file to the repository that matches the choice.

## Disclaimer

Independent project, not affiliated with Peugeot, Stellantis, Continental, TomTom or Google. All trademarks belong to their owners. Use this information at your own risk.

## Contact

_To be added._
