# Box Wiring — Hammond 1590A

## Enclosure

Hammond 1590A: 92 × 38 × 31 mm die-cast aluminium.

Two faces available for panel-mount sockets. Use the two short (38mm) end faces:
- **Input face:** 2 × RCA sockets (L in, R in)
- **Output face:** 4 × RCA sockets (L-HF, L-LF, R-HF, R-LF)

## Panel Layout

```
INPUT FACE (2 sockets)          OUTPUT FACE (4 sockets)

  +------------------+            +------------------+
  |                  |            |                  |
  |   [L-in] [R-in]  |            | [L-HF] [L-LF]   |
  |                  |            | [R-HF] [R-LF]   |
  +------------------+            +------------------+
```

Label each socket with a paint marker or engraved label.

## Internal Wiring — Left Channel

```
J1 (L-in) hot  ──────────────────────────────────────────────── J3 (L-HF) hot
                                  │
                              C_high_L (10nF, series)
                                  │
                              ────┤ (junction point)
                                  │
                              R_low_L (2.4kΩ, series)
                                  │
                              ────┤──────────────────────────── J4 (L-LF) hot
                                  │
                              C_low_L (22nF, shunt)
                                  │
                                 GND ──────────────────────────── enclosure / all socket grounds
```

## Internal Wiring — Right Channel

Identical to left channel using R_low_R, C_high_R, C_low_R, J2, J5, J6.

## Ground

All RCA socket grounds connect to the die-cast aluminium enclosure body. The enclosure is the common ground. Do not isolate socket grounds from the enclosure.

Use a short wire from each socket ground lug to a common ground point (a solder tag bolted to the enclosure floor is convenient), then a single wire from that point to the enclosure body if needed.

## Point-to-Point Construction

No PCB is required. Construction options:

1. **Direct to socket terminals:** Solder components between socket hot terminals and a short piece of stiff tinned copper wire acting as a bus. Suitable given the small component count.

2. **Veroboard offcut:** A small piece of stripboard glued to the enclosure floor can hold the 6 components neatly, with short flying leads to the sockets.

Keep all internal wiring short. If any run exceeds ~30 mm, use shielded wire with the shield grounded at the input end only.

## Socket Drilling

RCA chassis sockets typically require a **9 mm** or **3/8 inch** hole. Check your specific socket before drilling.

Recommended layout for the 38 mm face (2 sockets):
- Centre holes at 10 mm and 28 mm from one edge, vertically centred

Recommended layout for the 92 mm face (4 sockets) — but note the 1590A long face is only 31 mm tall, so use the 92 mm wide × 31 mm tall face with care:
- Better to use the lid face (92 × 38 mm) for the 4-output side if clearance is tight
- Or consider a slightly larger enclosure: Hammond 1590B (111 × 60 × 31 mm) gives more panel room

## Verification Before Use

Before connecting to amplifiers:

1. With a multimeter, verify continuity from each output hot terminal to the corresponding input hot terminal (through the filter components).
2. Verify no DC path from any hot terminal to ground (the capacitors should block DC — confirm with resistance measurement, should read open or very high).
3. Verify all socket grounds connect to enclosure.
4. Remove Tannoy bi-wire shorting links before connecting the second amplifier.
