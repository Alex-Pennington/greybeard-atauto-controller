# Requirements — revision 0.1 draft

Evidence D manufacturer documentation; O owner report; P proposed requirement; M measured actual unit (none); U unknown. All SHALL requirements below are P. Host-first external monitoring; factory tuning algorithm unchanged. No hardware control in M1.

| ID | Requirement |
|---|---|
| ATA-01 | Separate transport, clock, codec, observation and policy through mockable interfaces. |
| ATA-02 | Preserve installed tuner firmware, bootloader, memory and motor calibration; no upload/readback/reset. |
| ATA-03 | Boot/reset/disconnect and unverified profile inhibit all physical action and simulated operating readiness by default. |
| ATA-04 | Separate requested, commanded and observed state; ACK not motion completion. |
| ATA-05 | Strict bounded native frame parser validates address, command, length, BCD and profile. |
| ATA-06 | Version-gate response shapes, modes and external switch features; no guessed compatibility. |
| ATA-07 | Only read-status/read-power native request generation in M1, mock transport only. |
| ATA-08 | Preserve raw output/mode/motor/position/status and detector fields; unknown invalid, not zero. |
| ATA-09 | SET L and all native mutation commands blocked; no guessed encoding or implicit write. |
| ATA-10 | No carrier generation, external tuner handshake, radio CAT forwarding or automatic frequency following. |
| ATA-11 | Model memory recall/position intent separately from current-context match; stale match invalidates readiness. |
| ATA-12 | No operating permission when either motor moving/commanded, tuner searching, mode/output uncertain or feedback stale. |
| ATA-13 | Any future motion/route/mode change requires verified RF absence and independent inhibit; never hot-switch. |
| ATA-14 | Separate manual low-power tuning eligibility from normal operating readiness; default integrated path blocked. |
| ATA-15 | Native auto-tune behavior, front-panel changes and QRO keyline availability must be verified and contained before physical integration. |
| ATA-16 | Raw detectors not calibrated watts; no valid power/SWR until qualified calibration and valid paired readings. |
| ATA-17 | Independent hardware RF detection and exciter inhibit required; QRO keyline alone not sufficient. |
| ATA-18 | Fault/timeout/peer loss immediately revoke permissions, maintain inhibit and do not force tuner motion. |
| ATA-19 | Explicit safe acknowledgement only; return DISARMED, no retry/rearm or auto power cycle. |
| ATA-20 | One native transaction outstanding; late/echo/unsolicited/malformed frames cannot satisfy another transaction. |
| ATA-21 | Report provenance, age, units, calibration, context, session and validity; keep private data out of repo. |
| ATA-22 | Do not modify companion controllers or claim operational authorization from hardware coverage. |
| ATA-23 | Physical commissioning requires approved jumper/cable, firmware/hardware profile, independent protection and actual measured limits. |

## State model

DISARMED default; OBSERVING read-only simulated telemetry; PREPARE simulated explicit intent under independent inhibit; POSITIONING synthetic observed movement, no native write; MATCH_PENDING settled position not yet independently qualified; READY synthetic operating readiness only after explicit arm, valid current context and all safety prerequisites; STOPPING revoke readiness and preserve path until independent RF absence; FAULT latched, explicit safe acknowledgement. No real transmit output. Priority: inhibit/fault > stop > context changes > operator intent > telemetry. RF unknown is not absence. No direct state recovery on reconnect. Separate eligibility flags for manual tuning and normal operation; neither is a transmitter command.

Use monotonic ms, integer positions, Hz, mV/mA/mW with explicit calibration. Raw detector units counts. For calibrated paired forward/reflected powers above noise floor with 0 <= Pr < Pf, SWR=(1+sqrt(Pr/Pf))/(1-sqrt(Pr/Pf)). No conversion from raw codes without validated transfer function. Preserve saturated and invalid raw data; never report false zero. Match evidence context includes antenna route, frequency generation, mode, power envelope and session. No published time treated as verified latency.
