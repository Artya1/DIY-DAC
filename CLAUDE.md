# DIY DAC

Personal-use USB/TOSLINK DAC + headphone amp, built to beat an Audioengine D1. Budget ~$150. Max two builds: build 1 = off-the-shelf modules wired together, build 2 = custom carrier PCB for the same modules.

Chain: USB-C -> ADuM3160 isolator -> Raspberry Pi Pico 2 running DSPi (USB audio, EQ, volume) -> ES9039Q2M/ES9038Q2M DAC module -> RCA out + Lusya TPA6120A2 headphone amp (6.35 mm + 3.5 mm). TOSLINK in via optical receiver.

Source of truth:
- `docs/requirements.md`: requirements
- `decisions.md`: dated design decisions (decision, alternatives, rationale)
- `bom.csv`: parts, role, estimated price, link, status
- `docs/status.md`: what is ordered / built / tested

Folders: `firmware/`, `hardware/`, `enclosure/`, `docs/datasheets/`.

Conventions: prices in bom.csv are estimates (USD) until ordered. Leave links blank rather than guessing. When a decision is made, add a dated entry to decisions.md and update bom.csv.
