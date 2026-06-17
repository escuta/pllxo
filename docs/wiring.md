# Box Wiring — Hammond 1590A

## Enclosure

Extruded aluminium, 100 × 56 × 56 mm, with removable drilled end plates. This style (common in the mono_sum_box and channel_router builds) has two flat aluminium end plates that unscrew from the extrusion body, making drilling and filing clean and straightforward.

Internal width at the end faces is approximately 52–53 mm after wall thickness.

- **Input face (rear plate):** 2 × RCA sockets (L in, R in)
- **Output face (front plate):** 4 × RCA sockets (L-HF, L-LF, R-HF, R-LF)

## Panel Layout

End plates are 56 × 56 mm. Use a step drill; deburr inside before assembly.

```
INPUT PLATE (56×56mm, 2 sockets)    OUTPUT PLATE (56×56mm, 4 sockets)

  +------------------+                +------------------+
  |                  |                |                  |
  |  [L-in] [R-in]   |                | [L-HF]  [R-HF]  |
  |                  |                | [L-LF]  [R-LF]  |
  +------------------+                +------------------+
```

Suggested centres for 4-socket plate: 14mm and 42mm from left edge, 18mm and 38mm from bottom edge — gives ~14mm clearance between socket flanges with standard 12mm-flange RCAs.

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

RCA chassis sockets typically require a **9 mm** hole. Check your specific socket before drilling — step drill to size, then file if needed.

The end plates unscrew from the extrusion, making it easy to clamp them flat for drilling. Mark centres with a centre punch before drilling to prevent the bit walking on the aluminium surface.

## Verification Before Use

Before connecting to amplifiers:

1. With a multimeter, verify continuity from each output hot terminal to the corresponding input hot terminal (through the filter components).
2. Verify no DC path from any hot terminal to ground (the capacitors should block DC — confirm with resistance measurement, should read open or very high).
3. Verify all socket grounds connect to enclosure.
4. Remove Tannoy bi-wire shorting links before connecting the second amplifier.
