# Requirements

## Goal
Personal-use DAC + headphone amp that measures and sounds better than the Audioengine D1 (ES9018, maker spec ~92 dB SINAD, -85 dB crosstalk, 2 Vrms).

## Budget
~$150 total for build 1. Flag the BOM if it goes over.

## Power and noise
- One power cable for the whole box, USB-C preferred. No external power brick. (The PC's USB data cable is separate.)
- No audible hiss or coil whine, from the speakers, the headphones or the box itself. A part that causes it does not stay.
- Power is split before the DAC board, not taken from the DAC board's power jack.

## Builds
Max two:
1. Module prototype (off-the-shelf modules wired together), built in four tested stages (see decisions.md).
2. Carrier PCB hosting the same modules.

## Core parts
- Controller: Raspberry Pi Pico 2 W + DSPi firmware (USB audio, EQ, volume).
- DAC board: XF-AUDIO ES9039Q2M.
- Headphone amp: TPA6120A2 board, model not decided (CIRMECH WM-004 or Lusya).
- USB isolation: USB isolator stick between the PC and the Pico.
- Power: the user's own USB-C charger (9 V or 12 V, 18 W or more) through a plug-in adapter.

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
