# DE2-115 Audio Firmware

This project contains the Terasic DE2-115 audio demo firmware and the related Windows 11 control app. The Nios II firmware drives the audio codec, stores captured samples in SDRAM, and supports both board controls and USB/app-driven control.

## What This Project Does

The firmware supports a simple record-and-play workflow:

1. Record audio from MIC or LINE-IN.
2. Store the captured samples in SDRAM.
3. Play the recorded buffer back through the audio codec.
4. Report status on the LCD, LEDs, and 7-segment display.

It also includes USB command handling for app control and built-in diagnostics for audio and memory validation.

## Features

- Record audio from MIC or LINE-IN.
- MIC boost control.
- Playback with optional zero-cross control.
- Selectable sample rates: 96 kHz, 48 kHz, 44.1 kHz, 32 kHz, and 8 kHz.
- LCD status messages for record, play, and error states.
- LED signal-strength display during audio activity.
- 7-segment display for elapsed record/play time.
- SDRAM-based sample storage.
- Automatic stop when record buffer is full or playback reaches the end of the buffer.
- USB/app-driven control through 8-byte packets.
- Board-switch fallback control when USB/app control is not used.
- Built-in MBIST memory test for SDRAM.
- Built-in BIST audio loopback test.
- Built-in spectrum capture/validation mode.
- Trace capture and readback for diagnostics.
- Windows 11 WinUSB control app support.
- SW16 reset support that re-triggers USB detach/reattach so Windows can re-enumerate without unplugging the cable.

## Board Controls

- KEY3: Start/stop recording.
- KEY2: Start/stop playback.
- SW0: Select MIC or LINE-IN input.
- SW1: Enable or disable MIC boost.
- SW2: Enable or disable zero-cross playback.
- SW5/SW4/SW3: Select sample rate.
- SW16: System reset and USB re-enumeration trigger. Use this to restart the firmware and refresh the USB connection instead of physically detaching the cable.

## USB / App Commands

The USB path lets the Windows app control the recorder/player without using the board switches. The firmware keeps the same audio control model for both board input and USB input, so a USB config packet can set the active audio source, MIC boost, zero-cross mode, and sample rate before starting record or play.

The firmware accepts fixed 8-byte USB packets with this format:

- Byte 0: `0xA5` magic
- Byte 1: command
- Byte 2: config flags
- Byte 3: sample-rate code
- Byte 4-7: reserved

Config flags use these bits:

- Bit 0: MIC input when set, LINE-IN when clear.
- Bit 1: MIC boost when set.
- Bit 2: DAC zero-cross playback when set.

Sample-rate codes map to these rates:

- `0`: 96 kHz
- `1`: 48 kHz
- `2`: 44.1 kHz
- `3`: 32 kHz
- `4`: 8 kHz

Supported commands:

- `0x01` CONFIG: Apply the config bytes and return the active settings.
- `0x02` RECORD: Apply the config bytes and request recording.
- `0x03` PLAY: Apply the config bytes and request playback.
- `0x04` MBIST: Run the SDRAM memory BIST.
- `0x05` BIST: Run the audio loopback BIST.
- `0x06` SPECTRUM: Run spectrum capture and validation.
- `0x07` TRACE_INFO: Return trace metadata for the most recent diagnostic capture.
- `0x08` TRACE_READ: Read back a captured trace sample by index.

The firmware replies with an 8-byte response starting with `0xCC`.

Response bytes are used as follows:

- Byte 0: `0xCC` acknowledgment.
- Byte 1: echoed command.
- Byte 2: active config flags or status code.
- Byte 3: active sample-rate code or status step.
- Byte 4-6: command-specific detail fields.
- Byte 7: event mask or trailing status byte.

In normal operation, the USB app can do all of the following:

- Read the current configuration from the firmware.
- Set the input source and sample rate.
- Trigger record and playback from the PC.
- Run SDRAM memory validation from the PC.
- Run audio loopback validation from the PC.
- Pull trace metadata and trace samples for diagnostics.

If USB/app control is not active, the firmware can still fall back to the physical board switches and keys.

For USB recovery, SW16 is the supported no-replug path: toggle SW16 to reset the board, let the firmware perform its detach/reattach sequence, and wait for Windows to enumerate the device again.

## Build And Run

Firmware build:

```bat
software\build_nios_firmware.bat
```

If needed, the firmware ELF is built under the `software\sbt_app` tree.

For the Windows app, see:

- `windows11_app/DE2AudioControl`

## Notes

- Normal record mode captures real LINE-IN audio by default in the current firmware flow.
- The code keeps a board-switch fallback path, so the firmware can still run without the USB app.
- Diagnostic output is printed to the Nios II console.
