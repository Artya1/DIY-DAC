# DIY DAC

Personal-use USB/TOSLINK DAC + headphone amp, built to beat an Audioengine D1. Budget ~$150. Max two builds: build 1 = off-the-shelf modules wired together, build 2 = custom carrier PCB for the same modules.

Chain: PC USB -> USB isolator -> Raspberry Pi Pico 2 W running DSPi (USB audio, EQ, volume) -> XF-AUDIO ES9039Q2M DAC board -> RCA out + TPA6120A2 headphone amp (6.35 mm + 3.5 mm; board not decided, see decisions.md). TOSLINK goes to the Pico and is decoded by DSPi. Power: one USB-C cable from the user's charger. No audible hiss or coil whine is a main requirement.

Build 1 goes in four stages, each tested before the next is bought. See decisions.md (2026-12-23). Stage 1 parts come from AliExpress and Micro Center only (2026-12-30).

Source of truth:
- `docs/requirements.md`: requirements
- `decisions.md`: dated design decisions (decision, alternatives, rationale)
- `bom.csv`: parts, role, estimated price, link, status
- `docs/status.md`: what is ordered / built / tested

Folders: `firmware/`, `hardware/`, `enclosure/`, `docs/datasheets/`.

Conventions: prices in bom.csv are estimates (USD) until ordered. Leave links blank rather than guessing. When a decision is made, add a dated entry to decisions.md and update bom.csv.
