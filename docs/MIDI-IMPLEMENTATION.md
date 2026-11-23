# FM-1: MIDI implementation (verified map)

Device: M-VAVE (Cuvave) FM-1, a pocket DX7-style FM synthesizer (JieLi AC791N). The repo name says "mwave"; the device is the M-VAVE FM-1, not a Waldorf microWave.

Read this first: the official M-VAVE MIDI reference was read on 2026-11-23: "FM-1 MIDI EN.docx" and "FM-1 MIDI CN.docx" (same content; M-VAVE download page, `software/releaseNote/firmware/` on yms-file-store.oss-cn-hongkong.aliyuncs.com) and the firmware release notes "FM-1.txt" (V16, dated 2026-10-20, Chinese). **The two documents disagree about FX control numbers.** The MIDI docx lists FX on CC 0 to 23; the V16 notes say that mapping is disabled from firmware 016 and FX uses CC 70 to 93. The MIDI docx carries no version or date, so treat its FX table as the older (before V16) layout. Check which firmware the unit runs before relying on either. Status of everything in the official sections below: `documented`, `untested` on the owner's unit.

Status column meaning: `documented` = stated in a manufacturer document, `community` = stated in a community reverse-engineering document we read, not captured by us, `captured` = from the owner's device (none yet), `untested` = nothing confirms it on the owner's unit. Nothing in this file is hardware verified.

## Sources read (2026-11-16)
| Short name | Document | Kind |
|---|---|---|
| AL-255 OTA | AL-255/FM-1-RE, `docs/io/11-ota-protocol.md` (no version number; says it is byte-verified against ALSA-seq captures of M-UPGRADE under Wine, and a Windows reflash on 2026-09-04) | community |
| aroum RE | aroum/fm1-custom-fw, `REVERSE_ENGINEERING.md` sections 2 and 4 | community |
| KingParamount | KingParamount/fm1-factory-presets, `docs/protocol-and-provenance.md` | community |
| awesome-fm-1 | cicloid/awesome-fm-1 README (links only) | list |

Not opened: the manuals.plus and device.report copies of the user manual, and the SynthHub CC chart pages (SynthHub says its own chart is "real unit not yet checked"; that host was also unreachable). A search summary said the manual lists USB MIDI, BLE MIDI, 3.5 mm MIDI IN (31250 baud), note on/off with velocity, pitch bend, control change, program change 0 to 127 and DX7-style bank import. That is a search summary, not a page we read, so it is not in the tables below.

## Transport
| Item | Value | Source | Status |
|---|---|---|---|
| USB MIDI, normal mode | VID:PID `4c4a:c755`, "FM-1 Midi" composite (USB MIDI + audio) | AL-255 OTA | community |
| USB MIDI, OTA loader | VID:PID `4d4a:4155`, "ota-FM-1" | AL-255 OTA | community |
| Linux ALSA port name | seen as `USB Composite Device MIDI 1` in a Wine capture on the author's machine | AL-255 OTA | untested here |
| 3.5 mm TRS MIDI IN, 31250 baud, input only | | aroum RE section 1.2 | community |
| Firmware V16 (2026-10-21): 8 parts on MIDI channels 1 to 8 | | aroum RE section 1.1 | community |
| The unit accepts DX7 bank SysEx but has no export of its own ("receives SysEx but never sends it", apart from identify replies and acknowledgements) | | KingParamount | community |

## SysEx (all manufacturer bytes `00 32`)
| Message | Bytes | Direction | Source | Status |
|---|---|---|---|---|
| Identify query | `F0 00 32 45 00 00 00 40 7F F7` | host to FM-1 | AL-255 OTA, KingParamount | community, untested here |
| Identify reply | `F0 00 32 45 58 01 00 00 23 4D 5A 44 ...` 41 bytes, 34 bytes after 7-bit unpack, holds `FM-1_014` or `FM-1_015` style id | FM-1 to host | AL-255 OTA, aroum RE 4.1 | community |
| Enter-upgrade command | `F0 22 24 35 7F F7` | host to FM-1 | AL-255 OTA, aroum RE 4.2 | community; **starts a firmware update, this tool never sends it** |
| Read request / data response frame | after unpack: `00 59 30`, body_length u24le, flash_type u8, address u32le, requested_length u24le, data, checksum | both | AL-255 OTA | community |
| Frame checksum | `~sum(bytes from flash_type through data) & 0xFF`; frame valid only if `body_length + 7 == decoded length` | | AL-255 OTA | community |
| 7-bit packing | continuous LSB-first 8-to-7 bit stream | | AL-255 OTA, aroum RE 4.3 | community |
| Finish | device asks address `0xF0000000`, length 8; host answers `"success\0"` | | AL-255 OTA | community |
| Preset restore, setup message | `F0 00 32 05 29 00 00 40 02 00 <slot> 00 00 20 <ck> F7`, slot 00/20/40/60 | host to FM-1 | KingParamount | community; meaning unknown, do not send |
| Preset restore, voice block | `F0 00 32 09 41 40 00 40 02 00 <slot> ...` 1190 bytes, slot 00 to 78 step 08; checksum method not known | host to FM-1 | KingParamount | community; do not send |
| Acknowledgement | `F0 00 32 01 08 00 00 00 00 7F 01 F7` | FM-1 to host | KingParamount | community |
| DX7 32-voice bank import | `F0 43 00 09 20 00 <4096 bytes> <checksum> F7`, checksum `(128 - (sum & 0x7F)) & 0x7F` | host to FM-1 | KingParamount (standard Yamaha format) | community; import overwrites the stored banks |
| Stock updater timing | 2000 ms pause after the upgrade command, 8000 ms receive timeout, reply to `0xE0000000` (verify done) with `success\0` | | AL-255 OTA (decompiled M-UPGRADE worker) | community |

The aroum RE document says the device answers only to parameter id `0x40` on the identify query; other ids give no reply. The "syscmd" commands 17 to 48 in AL-255 OTA are normal-mode device control; that document warns that guessed requests (especially 33 to 36 and 48) must not be sent to the only recoverable device. We do not send them.

## Official MIDI messages (documented; untested on the owner's unit)
Source: "FM-1 MIDI EN.docx" (no version number or date printed). Channels: the note channel (`midich`) defaults to All (omni); the FX channel (`effectch`) defaults to MIDI channel 2; real-time messages have no channel.

| Message | Byte | Data | Response |
|---|---|---|---|
| Note On | 9n | note, velocity 1 to 127 | sounds (velocity 0 = note off) |
| Note Off | 8n | note | key release |
| Program Change | Cn | 0 to 127 | voice 001 to 128 |
| Pitch Bend | En | 14-bit | pitch bend |
| Channel Aftertouch | Dn | 0 to 127 | channel aftertouch |
| Mod Wheel | Bn, CC 1 | | modulation (not on the FX channel, see below) |
| Sustain | Bn, CC 64 | | sustain, released on off |
| Clock / Start / Continue / Stop | F8 / FA / FB / FC | | follows external BPM; Start from step 0; Continue acts like Start (no resume); Stop |

Warning printed in the document: CC 1 sent on the FX channel (default channel 2) acts as an FX parameter (Filter Type), not as mod wheel. Send it on another channel. Pitch bend works on any channel.

### FX control numbers, MIDI docx layout (older firmware, CC 0 to 23, on the FX channel)
Switch values: 0 = off, 1 or more = on.

| CC | Effect | Parameter | Range |
|---|---|---|---|
| 0 / 1 / 2 / 3 | Filter | Switch / Type (0 LPF, 1 BPF, 2 HPF) / Cutoff / Q | on-off / 0 to 2 / 0 to 107 / 0 to 10 |
| 4 / 5 / 6 / 7 | Reverb | Switch / Type (0 Room, 1 Hall, 2 Plate) / Decay / Mix | on-off / 0 to 2 / 0 to 100 / 0 to 100 |
| 8 / 9 / 10 / 11 | Delay | Switch / Decay / Rate / Mix | on-off / 0 to 100 each |
| 12 / 13 / 14 / 15 | Distortion | Switch / Gain / Tone / Level | on-off / 0 to 100 each |
| 16 / 17 / 18 / 19 | Chorus | Switch / Freq / Depth / Mix | on-off / 0 to 100 each |
| 20 / 21 / 22 / 23 | Phaser | Switch / Freq / Depth / Mix | on-off / 0 to 100 each |

### Firmware V16 changes (release notes dated 2026-10-20, Chinese text)
- FX external MIDI control now uses consecutive CC 70 to 93, only on the channel set as Effect Ch: Filter 70 to 73, Reverb 74 to 77, Delay 78 to 81, Distortion 82 to 85, Chorus 86 to 89, Phaser 90 to 93. Each group covers that effect's switch and parameters. **The notes do not say which CC in a group is which parameter, so no per-CC assignment is written here.**
- The old FX mapping on CC 0 to 23 is disabled. CC 1, 2 and 4 stay voice modulation, CC 7 is master volume, CC 11 is expression (0 to 127, per voice on a matching channel); CC 121 restores that voice's expression to 127 (it does not do a full controller reset).
- Other documented MIDI changes in V16: arpeggiator accepts external MIDI notes; CC 7 and CC 11 routing was fixed when the instrument channel and Effect Ch overlap.

### SysEx single-parameter write (documented, untested, not sent by this repo)
`F0 43 10 pp qq vv F7`: parameter number = pp x 128 + qq (0 to 155), value vv. The document gives no parameter list for it, so no parameter numbers are assigned here.

## NRPN and other community notes
No NRPN is documented. Community pages (SynthHub charts for stock V15 and custom firmwares, the Felucca emulator mapping CC 20 to 27 to panel knobs) are firmware specific and are not used.


## What the updater in this repo does with this
- `tools/gear_updater/fm1_frames.py` decodes frames that were *received* (7-bit unpack, length rule, checksum). It has no request builder and the tool has no send path.
- `tools/gear_updater/sysex.py` checks `.syx` files, including the DX7 bank length and checksum.
- `gear_updater.py monitor` listens to one port and prints bytes; it sends nothing.
- Identify is a plain query, but it is still a write to the device, so it stays unsent until the owner confirms it is wanted and we have a capture from the owner's unit.
