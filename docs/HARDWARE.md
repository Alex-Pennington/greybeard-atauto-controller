# Hardware baseline — not approved wiring

Owner reports a 2006 Palstar AT-AUTO with firmware updated by Kessler Engineering. Actual revision unknown; do not publish identifying unit details. Not the later Palstar HF-AUTO. Host-first design, no new MCU necessary for native serial. Optional independent instrumentation/inhibit MCU later.

## Manufacturer ratings (S1)

| Parameter | Documented |
|---|---|
| Frequency coverage | 1.8–54 MHz |
| Carrier / SSB PEP | 1500 W / 1800 W (later product literature, not verified for unit) |
| Matching range | 15–1500 ohms |
| Network | stepper-driven T network, roller L and differential variable C |
| Outputs | coax and balanced via 4:1 current balun |
| Tuning time | approximately 1–30 s, not guaranteed |
| DC supply | 12 V, approx 3.5 A tuning and 100 mA idle |
| Dimensions / mass | 12.5 x 6.25 x 17 inches; 17 lb |
| Data | RS-232 or 5 V open-collector CI-V |

Ratings do not certify actual load, voltage, component condition or digital duty cycle. The front-panel cross-needle meter and controller detector circuits are separate (S2/S3 ch10); meter range selection is not a software calibration. No unit measurements yet.

## Serial and control

S3 table 8.1 describes DB9 pin 2 data out, pin 3 data in, pin 5 signal ground, pin 7 processor reset. Verify connector orientation and actual hardware. Power connector pin 2 supply, pin 3 return, pin 1 NC per same table; not a build instruction. CI-V open-collector port is not RS-232 or a direct TTL UART. Prefer dedicated qualified RS-232 adapter, explicit device path, no shared bus in initial bench stage. Baud/framing/address and jumper state must be verified from actual menus/documentation. No guessed wiring.

**Reset hazard:** Manufacturer requires Reset Enable jumper open for PC remote control. RTS can reset or hold processor in reset and damage hardware; require qualified confirmation of open jumper and a reviewed cable excluding reset line before connecting. Software flow-control settings alone do not establish safety. Do not use a firmware-upload cable for remote control.

**Firmware hazard:** Pre-Oct-2009 units normally had bootloader I; upload can damage motor drivers. A firmware update does not establish bootloader replacement. No update, reset via RTS, firmware readback or motor disconnection procedure authorized. Keep installed firmware. Determine actual version from owner-supplied display/service information; exact inductor variant also unknown.

**QRO keyline:** Optional/retrofit hardware on older units. Do not assume present or functional from firmware version. Inspect actual rear panel and documentation, measure interface only after owner review. Its function is not an independently qualified exciter inhibit. Native external tuner handshake can request a carrier from compatible radios; keep disconnected in initial stages. No handshake or CAT pass-through to a real radio.

## Required physical evidence

Confirm supply protection/current, grounding, electrical levels, jumper/cable, installed firmware, bootloader and inductor variant, QRO retrofit and local control behavior. Use qualified rated enclosed load and independent RF monitor only after explicit approval. Prevent access to high-voltage RF components; no open enclosure RF testing. Document independently observed RF absence, motor settling, relay/output confirmation, limits and power-loss behavior. No physical test by coding agent in M1.
