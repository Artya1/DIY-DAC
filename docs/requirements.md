# Requirements

## Goal
Personal-use DAC + headphone amp that measures and sounds better than the Audioengine D1 (ES9018, maker spec ~92 dB SINAD, -85 dB crosstalk, 2 Vrms).

## Budget
~$150 total for build 1. Flag the BOM if it goes over.

## Builds
Max two:
1. Module prototype (off-the-shelf modules wired together).
2. Carrier PCB hosting the same modules.

## Core parts
- Controller: Raspberry Pi Pico 2 + DSPi firmware (USB audio, EQ, volume).
- DAC board: ES9038Q2M or ES9039Q2M.
- Headphone amp: Lusya TPA6120A2.
- USB isolation: ADuM3160.
- Clean (low-noise) PSU as its own BOM line.

## I/O
| Type | Connector | Required |
|---|---|---|
| Input | USB-C | Yes |
| Input | TOSLINK | Yes |
| Output | RCA (to Fosi BT20A Pro) | Yes |
| Output | 3.5 mm headphone | Yes |
| Output | 6.35 mm headphone | Yes |
| Output | 4.4 mm balanced | Optional (build 2) |
| Output | Sub out | No |

## Loads
HD 58X, Ananda, SRH440A, IEMs (low noise floor needed for IEMs).

## Sources
Raspberry Pi 5 running MPD (TOSLINK), PC (USB), CD transport (TOSLINK).
