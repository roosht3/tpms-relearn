# Changelog

## 0.2.1 (2026-11-29)

- Wait up to 400 ms for the TPMS unit instead of 200 ms. A 2022 Corolla sometimes answered too late, which stopped writes with "Expected ISO-TP clear-to-send flow control" (#1)
- Retry a read once when the TPMS unit doesn't answer. Writes are still never retried
- Error messages now include what the adapter replied
- Compatibility: 2022 Corolla with a classic Bluetooth adapter on Windows, read and write

## 0.2.0 (2026-11-11)

- Classic Bluetooth and USB adapters: connect with `--port` (COM5, /dev/cu.OBDII, /dev/rfcomm0). `scan` now lists serial ports too (#1)
- Windows support: install instructions, Bluetooth address help, and Windows in the test workflow
- Simpler install for everyone: `pip install` from GitHub, no git needed
- `scan` output is now an object with `bluetooth_le` and `serial_ports` lists instead of a single list

## 0.1.0 (2026-11-04)

First release.

- `scan`, `inspect`, `probe`, `read`, `plan`, and `write` commands
- Toyota `can` profile, tested end to end on a 2023 C-HR with a Veepeak OBDCheck BLE
- Toyota `uds` profile (untested)
- Read-before-write check, automatic backups, single write attempt, read-back verification
- Session logs for every adapter command and reply
