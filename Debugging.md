# Debugging

Path: `/debugging`

Capture [Monitor](Monitor) traffic to the SD card and inspect logs or `config.txt` right in the browser.

## Tools

- **Debug Mode (`debugmode`, live):** Records all Monitor lines to `/logs/debug_NNNNN.log` on the SD card.
  - Max **`1 MiB` per session**; automatically keeps the **`5` most recent** log files.
- **Debug Log Files:** Lists saved logs (newest first) with size, **View** (inline monospace viewer), and **Open** (raw file in new tab).
- **Config File:** **View** live `config.txt` inline, or jump to [Backup & Restore](Backup-and-Restore).
