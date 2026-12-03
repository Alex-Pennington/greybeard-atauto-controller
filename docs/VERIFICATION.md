# Verification plan

M1 host-only. Use mock transport and fake clock, independent observations, synthetic traces; no devices.

| ID | Scenario / expected | ATA requirements |
|---|---|---|
| T01 | boot/reset/unverified profile denies readiness | 01–03 |
| T02 | split/coalesced frames and noise; bounded parser | 05 |
| T03 | invalid destination/source/command/length rejected | 05,20 |
| T04 | BCD invalid nibble, bounds, L three-byte status and C two-byte | 05,08,09 |
| T05 | unsupported pre-2.10 and unknown firmware profile rejected | 06 |
| T06 | status/power read fixtures only; writes blocked | 07,09,10 |
| T07 | all motor bits and direction, reserved bits unknown | 08,12 |
| T08 | output/mode/status enums, contradictory values inhibit | 08,12 |
| T09 | ACK or commanded stop does not prove settling | 04,12 |
| T10 | recall/context change invalidates match | 11 |
| T11 | stale/moving/searching evidence never ready | 12,18 |
| T12 | RF unknown/present or missing inhibit blocks simulated changes | 13,17 |
| T13 | PA bypass conflict and mutually exclusive eligibility | 14,15,22 |
| T14 | four detector counts, 1023/1024/>1024, saturation/noise | 08,16 |
| T15 | uncalibrated counts never watts; valid synthetic calibrated SWR, invalid denominator | 16,21 |
| T16 | timeout, echo, unsolicited and late frames quarantined | 20 |
| T17 | peer loss/host disconnect while ready revokes, no retry | 18,19 |
| T18 | unsafe ack rejected; safe ack DISARMED, no restore | 19 |
| T19 | malformed JSON, oversize, replay, heartbeat | 05,20,21 |
| T20 | fixed-seed event invariants, no RF or physical I/O, no companion modification | 01–23 |

Physical gates (not authorization): B01 actual revision/firmware/bootloader and QRO hardware inventory; B02 qualified reset jumper, cable and electrical review with isolated interface; B03 owner-supervised read-only trace with no radio/handshake; B04 observed motor/local control behavior under approved no-RF scope; B05 calibrated paired detector readings and rated manual fixture, separate RF approval; B06 independent inhibit/route/power-loss/EMC qualification and joint integration review; B07 installation and measured operating envelope signoff. Do not intentionally damage or force protection trips. All physical results NOT RUN.
