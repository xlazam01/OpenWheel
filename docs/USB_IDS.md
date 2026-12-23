# USB IDs (pid.codes)

OpenWheel uses VID **0x1209** (pid.codes, the shared vendor ID for open-source hardware). The PID
identifies the product; the ASCOM and INDI drivers find the wheel by VID/PID and then confirm it with
the `:32#` identify command.

| PID    | Product                | Status |
|--------|------------------------|--------|
| 0x2180 | OpenWheel Filter Wheel | assigned 2026-11-25: <https://pid.codes/1209/2180/>; used by current firmware builds |
| 0x0001 | pid.codes test PID     | used by older firmware builds (release 1.1.0 and earlier) |

The test PID 0x0001 is shared by many test devices: do not ship it, and do not run two different
0x0001 devices on one PC with the ASCOM driver. The drivers accept both PIDs.

The PID is set by `USBD_PID` in `fw/platformio.ini`. A wheel updated from older firmware re-enumerates
with the new ID (and usually a new COM port number); the drivers don't care.
