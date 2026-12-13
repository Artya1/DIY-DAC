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
