# Decisions

Log of design decisions for the DIY DAC. Newest entries at the bottom.
Each entry: date, decision, alternatives considered, rationale.

---

## 2026-12-12: Overall goal and scope

**Decision:** Build a personal-use DAC + headphone amp that beats the Audioengine D1 (current DAC). Max 2 builds.

**Context:** Sources are a Raspberry Pi 5 running MPD (TOSLINK out), a PC (USB) and a CD transport (TOSLINK). Speakers are driven by a Fosi BT20A Pro fed from the DAC's RCA output. Headphones: HD 58X, Ananda, SRH440A, IEMs.

**Rationale:** Audioengine D1 is ESS ES9018 based, maker spec THD+N <0.0025% (~92 dB SINAD), crosstalk -85 dB, 2 Vrms. A current-gen ESS DAC chip plus a dedicated headphone amp should clear that on paper.

---

## 2026-12-12: Two-stage build plan

**Decision:** Build 1 = off-the-shelf modules wired together (~$115-190). Build 2 = custom carrier PCB that hosts the same modules.

**Alternatives:** Full custom PCB from the start.

**Rationale:** Modules let the signal chain be validated and measured before committing to a board layout. Build 2 reuses the same parts so build 1 work is not wasted.

---

## 2026-12-12: Signal chain and I/O

**Decision:**
- Controller: Raspberry Pi Pico 2 (RP2350) running DSPi firmware (USB audio, EQ, volume).
- DAC: ES9039Q2M module (XF-AUDIO or RodRain).
- Headphone amp: Lusya TPA6120A2.
- USB isolation: ADuM3160 isolator.
- Inputs: USB-C, TOSLINK.
- Outputs: RCA (to Fosi BT20A Pro), 6.35 mm + 3.5 mm headphone jacks in parallel.
- 4.4 mm balanced output deferred to build 2.

**Alternatives:** CM5 as controller (rejected), XIAO RP2350 (rejected).

**Rationale:** DSPi gives USB audio, EQ and volume on a $5 board without writing a USB audio stack. ES9039Q2M is a current ESS part with headroom over the ES9018 in the D1.

**Open risks:**
- Power the Pico from the box supply, not only PC USB.
- IEM hiss with amp pot full up.
- TORX141 sourcing and 3.3 V compatibility.
- DSPi outputs left-justified 32-bit frames; confirm the DAC module's input format matches.
- Lusya amp may need a dual AC supply.

---

## 2026-12-13: Keep Pico 2 as the controller

**Decision:** Keep Raspberry Pi Pico 2 + DSPi as the controller.

**Alternatives:**
- Arduino Uno/Nano: too slow, no USB audio, no I2S.
- Teensy 4.x: capable, but no DSPi, so USB audio/EQ/volume would need more custom code.
- ESP32: no mature USB audio support, radio adds noise risk. Possible later as a separate Bluetooth input feeding the DAC over I2S or S/PDIF.
- XMOS: good USB audio, but no built-in EQ.
- STM32: USB audio would be DIY.

**Rationale:** Pico 2 + DSPi is the only option that covers USB audio, EQ and volume out of the box at low cost.

---

## 2026-12-13: Budget and I/O requirements

**Decision:**
- Budget target ~$150 total for build 1.
- DAC board can be ES9038Q2M or ES9039Q2M.
- Required I/O: USB-C in, TOSLINK in, RCA out, 3.5 mm + 6.35 mm headphone out. 4.4 mm balanced is optional (build 2).
- No sub out on the DAC. The sub keeps running from the Fosi BT20A Pro pre-out.
- BOM includes a dedicated clean PSU line.
- Max two builds: module prototype, then carrier PCB.

**Rationale:** Allowing ES9038Q2M widens module choice and can lower cost. A clean PSU matters more for noise than chip choice at this level.

**Status:** Estimated BOM is ~$157 for required items, ~$7 over target (~$147 if a separate S/PDIF receiver turns out not to be needed). Levers: ES9038Q2M module, cheaper enclosure, simpler PSU if the Lusya amp runs from single DC.

_Update 2026-12-13: TOSLINK decided (see below). Estimate now ~$144._

---

## 2026-12-13: TOSLINK input decoded by DSPi

_Update 2026-12-23: decoding in DSPi still stands. The PLR135/T10 is no longer made; see the receiver entry of 2026-12-23._

**Decision:** Decode TOSLINK in DSPi on the Pico 2. Optical receiver output goes straight to Pico GPIO 5 (DSPi S/PDIF input 1). No separate S/PDIF receiver module. Optical receiver: Everlight PLR135/T10, powered from 3.3 V.

**Alternatives:**
- WM8805 / DIR9001 / AK4113 receiver module (~$10) feeding DSPi's I2S slave input. Works and keeps EQ, but adds cost and wiring for no gain. Kept as fallback if DSPi S/PDIF input misbehaves.
- Toshiba TORX141: 3.3 V part (2.7 to 3.6 V, 15 Mb/s), fine electrically, but Toshiba TOSLINK parts are going obsolete.

**Rationale:**
- DSPi supports S/PDIF input: stereo 24-bit at 44.1/48/96 kHz, with the same per-input preamp, 10-band PEQ and volume as USB. Input switching is done in DSPi Console. DSPi follows the source clock by trimming its PLL (no resampling).
- PLR135/T10 is in production, runs 2.4 to 5.5 V, 16 Mb/s.
- BOM drops ~$13 (receiver module $10 removed, optical receiver $5 to $2): ~$157 to ~$144, under the $150 target.

**Constraints:**
- No 88.2/176.4/192 kHz over TOSLINK. Cap MPD output on the Pi 5 at 96 kHz.
- Power the optical receiver from 3.3 V only. Pico GPIOs are not 5 V tolerant.

---

## 2026-12-13: DAC board, headphone amp and amp transformer

_Update 2026-12-23: the DAC board stands. The Lusya amp and its transformer are open again, and the budget below is out of date. See the 2026-12-23 entries._

**Decision:**
- DAC: XF-AUDIO ES9039Q2M board, $43.69 ([listing](https://www.aliexpress.us/item/3256811429556088.html), sold by HIFI Cowboy Store). Fed by I2S from the Pico. It has its own oscillator and MCU, so DSPi does not need to configure it. RCA out to the Fosi. Powered from 12 V DC (reviewer reports it needs ~1.5 A). Op-amps are socketed.
- Headphone amp: Lusya TPA6120A2, finished board, $37.07, from the official LusyaTechnology Store ([listing](https://www.aliexpress.us/item/2251832704174985.html)). Single-ended only. 4.4 mm balanced stays deferred to build 2.
- Amp power: YHDC PTC10 toroid, 10VA, 2x115V primary, 15Vx2 secondary, $18.13, from the official YHDC Store ([listing](https://www.aliexpress.us/item/2251832517103448.html)). The Lusya listing specifies dual 12-20 V AC, 10-30 W toroid, on its own winding.
- Policy: buy from the manufacturer's own store where one exists. XF-AUDIO has no AliExpress store of its own; the HIFI Cowboy listing is the genuine XF-AUDIO board (name on silkscreen, 91 sold, 4.9 stars).

**Alternatives:**
- ES9038Q2M board: same price band, 129 vs 130 dB DNR on paper. No reason to take the older chip.
- TZT ES9039Q2M (OPA1642+OPA1612, 5-9 V, $31.88 + $7.13 shipping): reseller with 0 sales and 3.5 mm out only. Rejected.
- ES9039Q2M "I2C soft control" boards ($82+): DSPi will not configure the DAC over I2C. Rejected.
- 4-layer OPA1612 dual-rail board ($54-123): needs 5 V plus +-12 V, about +$20. Rejected for build 1.
- UNISIAN TPA6120A2 ($12.86): would bring the BOM to ~$149, but has 1 review. Rejected by user in favour of original-brand parts.
- YHDC PTC25 (25VA, $22.36): more than the amp needs.

**Rationale:**
- DSPi I2S output checked in its PIO source (`audio_i2s_clkout.pio`): standard I2S timing, 64fs BCK, 24-bit data MSB-aligned in 32-bit slots. "Left-justified" in the README refers to bit alignment in the slot, not LJ timing. Any I2S-input DAC works. Rates: 44.1/48/96 kHz.
- Every TPA6120A2 board found needs dual AC, so a transformer is unavoidable with this amp. It powers the amp only; the DAC and Pico run from a separate clean DC supply.
- ES9039Q2M (130 dB DNR, -120 dB THD+N chip spec) vs Audioengine D1 ~92 dB SINAD: the board's output stage and supply decide the real number. No independent measurements of this board were found. Measure build 1.

**Budget:** BOM now ~$153 with PSU-DC at $12 and enclosure at $8 (both targets, to confirm in the PSU/enclosure work). Levers: Lusya DIY kit instead of finished (-$3.61), app pricing on AliExpress.

**Open risks:**
- IEM hiss from the Lusya board. Fix: lower its gain resistors.
- XF-AUDIO board needs a ~1.5 A 12 V supply per a buyer review; size the DC supply for it.

---

## 2026-12-13: Optional front-panel OLED

**Decision:** Add a 0.91" SSD1306 128x32 I2C OLED as an optional BOM line, $2.33 ([listing](https://www.aliexpress.us/item/3256806851980220.html), 4K+ sold, 4.9 stars). Shows input, volume and sample rate. Runs from the Pico's 3.3 V on 2 I2C pins. Keep its wiring away from the DAC's analog side.

**Alternatives:** 0.96" SSD1306 128x64 (~$3): more room (EQ preset, level bar) but a squarer cutout.

**Rationale:** Cheap, low power, fits a thin front-panel slot. SSD1306 modules are commodity parts with no single original maker, so the pick is the listing with the most sales and the best rating. Display firmware is written by the user by hand.

**Budget:** required items ~$153; with the optional display ~$155.

---

## 2026-12-14: Op-amp upgrade for the DAC board

**Decision:** Add an OPA1612 (TI) on a SOIC-8 to DIP-8 adapter as an optional BOM line (~$9: ~$7.40 part + ~$1.50 adapter, plus distributor shipping unless combined with other DigiKey/Mouser parts). It replaces the stock dual op-amp in the XF-AUDIO board's DIP-8 socket.

**Plan:** Measure the board with the stock op-amp first, then swap and measure again, so the change is shown by data rather than assumed.

**Alternatives:**
- OPA2134PA (DIP-8, ~$9, no adapter): higher voltage noise (~8 nV/rtHz) than the NE5532 it replaces (~5 nV/rtHz). Not a clear upgrade.
- LME49720NA (DIP-8): discontinued.
- MUSES02/03: expensive, and its value is subjective.
- Op-amps from AliExpress/eBay: high risk of fakes. Buy from TI, DigiKey or Mouser only.

**Rationale:** OPA1612 is ~1.1 nV/rtHz with very low distortion, and it's the part used on the better ES9039Q2M boards. The expected gain is a lower noise floor, which helps with IEMs. The size of the gain on this board is unproven until measured.

**Budget:** required ~$153; with optional OLED and op-amp ~$170.

_Update 2026-12-14: sourcing checked. Cheapest genuine route is DigiKey: OPA1612AIDR $7.84 (12.8k in stock) + Chip Quik PA0001C adapter $6.49, USPS Ground Advantage $4.99 per shipment. TI.com is $6.76 but has no adapter. Put other small parts on the same DigiKey order to pay shipping once._

---

## 2026-12-23: One USB-C power cable

**Decision:** The build runs from a single power cable, USB-C. A small plug-in adapter asks the user's own USB-C charger for 12 V (Adafruit 6032) or 9 V (Adafruit 6031) and plugs into the DAC board's power jack. PC audio still uses its own USB data cable.

**Alternatives:**
- External 12 V brick (Mean Well GST25A12): rejected by the user, who wants one cable.
- Mains inlet with a supply inside the box: works, but puts wall voltage in the box and raises the cost.
- Adafruit 5991 USB-C power board ($9.95): does more than this build needs.

**Rationale:** The DAC board accepts 9 to 12 V and has its own regulator, so nothing else is needed for the DAC. This replaces the "12 V adapter + LT3045" BOM line.

**Constraint:** The charger must list 9 V or 12 V at 18 W or more. Its label has not been checked yet. The adapter does not filter anything, so the power is only as clean as the charger.

---

## 2026-12-23: Build 1 in four stages, each with a test

**Decision:** Buy and build in stages. Buy the next stage only after the current one passes.

| Stage | Adds | Go on if |
|---|---|---|
| 1 | Pico + DAC board on the desk, into the Fosi | Silent when paused, and preferred to the D1 at matched volume |
| 2 | USB isolator, EQ on optical | Silent with the PC connected, EQ works on both inputs |
| 3 | Headphone amp | Silent on IEMs, and better than the D1's headphone jack |
| 4 | Metal case, 6.35 mm jack, USB-C data socket, input button | Finished |

**Rationale:** The earlier plan bought parts for the whole box before any of it was proven. Stopping early still leaves a working DAC with EQ.

**Reference:** [DAC build plan](https://claude.ai/artifact/VRMPPNkYFFxTKNCcoyh9AY) has the wiring drawings and steps (private link). Its stage 3 drawing still shows the amp's power soldered to the DAC board's jack, which the 2026-12-24 entry below replaces.

**Status:** The user started on stage 1. Parts for stages 2 to 4 are the working plan and get confirmed before each order.

---

## 2026-12-23: Optical receiver replaced

**Decision:** Use the optical jack already on the DAC board and wire its signal pin to Pico GPIO 5 (pin 7). DSPi still does the decoding.

**Condition:** Measure the jack's supply in stage 2 first. At about 3.3 V, wire it. At 5 V, do not connect it, because that can damage the Pico. Use a separate Cliff FCR684208R receiver ($7.83) instead.

**Rationale:** The Everlight PLR135/T10 is no longer made.

---

## 2026-12-23: OPEN: headphone amp

**Status:** Not decided. Nothing for the amp should be ordered until stage 1 passes.

| | A: CIRMECH WM-004 | B: Lusya |
|---|---|---|
| Chip | TPA6120A2 | TPA6120A2 |
| Power | Same USB-C cable, through a +/-15 V converter board | Own wall cord and transformer |
| Amp + its power part | $10.02 | $55.20 |
| Full build | about $136 to $149 | at least $175 |
| Main risk | Hiss or whine from the converter; linked store has 3 reviews, which breaks the official-store rule | Over budget, breaks the one-cable requirement, mains wiring in the box, needs a bigger case |

**Why the Lusya is in question:** it is sold for a transformer. A builder's report on what looks like the same kit shows 15 V regulators, which need about 18 V going in. Not confirmed with Lusya.

**Before ordering A:** check CIRMECH's own store again for the finished board (it was sold out on 2026-12-23). Do not buy the kit version, which needs hot-air soldering.

---

## 2026-12-24: Silence is a main requirement

**Decision:** No audible hiss or coil whine. A part that causes either does not stay in the build. This is pass/fail in the stage 1 and stage 3 tests.

**Consequence:** The charger is the risk in stage 1 (first fix: try another charger). The +/-15 V converter is the risk in stage 3. One cable, about $150 and guaranteed silence cannot all be promised together; the tests decide.

---

## 2026-12-24: Split power before the DAC board

**Decision:** The amp's power is split off before the DAC board, not taken from wires soldered to the DAC board's power jack.

**Rationale:** The amp's power no longer depends on the DAC board, so the DAC can be swapped or returned without touching it. Both still share one charger, so this does not change the noise.

**Open:** the parts. Proposed for amp A: Adafruit 1351 splitter cable ($2.95) + Adafruit 368 screw-terminal socket ($2.00).

---

## 2026-12-24: Controller is a Pico 2 W

**Decision:** Use the Pico 2 W the user now has, instead of the plain Pico 2.

**Rationale:** Same RP2350 chip and pin layout. The DSPi page does not name the 2 W, so DSPi running on it is expected but not tested. The `DSPi-RP2350` file is the one to load. The onboard light may stay off.

**To check:** whether the board has header pins. Without them, a header has to be soldered on for the jumper wires.

---

## 2026-12-30: Stage 1 bought from AliExpress and Micro Center only

**Decision:** The user goes ahead with stage 1 and buys only from AliExpress and Micro Center. No DigiKey order.

**Consequence (working pick, not ordered):**
- One USB-C PD to 5.5x2.1 mm power cable from AliExpress replaces the two Adafruit adapters (6032 and 6031). Same job: it asks the charger for 12 V or 9 V. Pick 12 V if the charger lists it, otherwise 9 V. Never 15 V or 20 V: the DAC board takes 9 to 12 V.
- Jumper wires come from Micro Center (Inland 3-pack, $4.99, includes female-to-female).
- DigiKey shipping ($4.99) drops out.

**Alternatives:** Adafruit's 9 V and 12 V USB-C cables (5449, 5450) at Micro Center: both pages say "No longer carried".

**To check before ordering:** price, seller rating and centre-positive plug on the power cable listing. It is a commodity part and does not meet the official-store rule.

**Stage 2 brought forward:** the USB isolator ($5.65, AliExpress) goes in the same order, to save a second wait. This is an exception to buying each stage only after the last one passes. The separate optical receiver still waits for the stage 2 voltage test.

**Open:** stages 3 and 4 still list DigiKey parts, and so does the optical receiver.

---

## 2026-12-30: Power cable rule: 9 V when the charger is unknown

**Working pick (not ordered, user has not confirmed):** Buy the 12 V cable only if the charger's label lists 12 V. If it does not, or the label has not been read, buy the 9 V cable. Fixed-voltage cable only, not one with a button or switch for the voltage.

**Rationale:**
- USB-C PD chargers above 15 W have to offer 9 V. 12 V is optional ([Renesas](https://www.renesas.com/en/support/engineer-school/usb-power-delivery-02)). So 9 V is the safe pick for an 18 W or larger PD charger.
- 12 V is still better where available: on 9 V the DAC's output stage has less headroom, and loud peaks may distort near full volume. Fix: keep DSPi's volume a few dB down.
- Adjustable cables also offer 15 V and 20 V, which is above the DAC board's 9 to 12 V range.

**Held until stage 1 passes:** splitter, screw-terminal socket, +/-15 V board, 5 V regulator. The splitter parts need a new source, because the picks so far are from DigiKey. Micro Center's 1-to-4 splitter (SKU 336271) showed no pickup or shipping on 2026-12-30.

---

## 2026-12-30: One power board for the DAC, Pico and amp (PROPOSED)

**Status:** The user asked for one power source feeding the DAC, Pico and amp. This is the proposal. Not confirmed, not ordered.

**Proposal:** `charger -> USB-C power cable -> splitter -> DAC board` and `splitter -> power board -> Pico (5 V), later the +/-15 V board (pass-through pins)`.

- Power board: the common "12 V to 3.3 V / 5 V / 12 V" module. 6 to 12 V in on a barrel jack; 5 V and 3.3 V out; one pin group is the input voltage passed straight through ([PiShop, $2.45](https://www.pishop.us/product/dc-dc-12v-to-3-3v-5v-12v-power-module-multi-output-voltage-conversion/)). Works on 9 V or 12 V.
- It replaces the Adafruit 368 screw-terminal socket and the Recom 5 V regulator.
- Pico: board 5 V -> 1N5817 diode (stripe toward the Pico) -> pin 39 (VSYS); GND -> pin 38. The diode allows USB and the board to be connected together. VSYS limit is 5.5 V, so never use the pass-through pins for the Pico.

**Rationale:**
- Its 5 V comes from AMS1117 linear regulators ([ProtoSupplies](https://protosupplies.com/product/multi-output-3-3-5v-power-module/)), which do not switch, so it adds no coil whine. The Recom part it replaces is a switching type.
- The DAC gets its own splitter plug instead of the board's pins: a reviewer says it wants a 1.5 A supply, and the current rating of the board's switch is not stated. A plug also removes the risk of reversed wires.

**Alternatives:** no single board with USB-C in and 5 V, 9/12 V and +/-15 V out was found. DFRobot DFR1015 ($5.30) gives one output at a time and is a switching type.

**Limit:** does not power the Raspberry Pi 5.
