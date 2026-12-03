# Native protocol evidence — simulator only

S2/S3 chapter 9, tables 9.1–9.3. Both editions describe CI-V-style binary frames: FE FE, destination, source, command, optional payload, FD. Addresses configurable; manufacturer examples use tuner E0 and controller 3A; fixture values only. No real serial connection. Use explicit version profile: revision notes indicate status/power response identifiers changed in v2.10. Do not infer installed compatibility. Accept only expected source/destination/command, exact payload shape and valid BCD; bounded parser with resync and timeout. No broadcast, radio-directed or arbitrary raw write API.

| Function | Command bytes (hex, before framing) | Scope |
|---|---|---|
| Status query | 06 05 | synthetic read |
| Detector query | 06 06 | synthetic read |
| Frequency memory recall | 05 + five BCD bytes | state-changing, blocked M1 real transport |
| Mode | 07 + mode | state-changing |
| Output | 08 + output | state-changing |
| Capacitor | 09 + two BCD bytes | state-changing |
| Inductor | 0A + ambiguous width | BLOCKED |
| Home | 0B | movement, blocked |
| Fine tune | 0C | movement and possible memory write, blocked |
| Radio selection | 0D (2023 edition) | external switching, blocked |

Packed BCD least significant digit-pair first; each nibble 0–9. Two bytes encode at most 9999, but SET L table gives 0–13120 and two bytes; status returns three. Both editions conflict. Do not guess truncation, LCD scaling or extra command byte. C documented 0–397; L status 0–13120, LCD indication L/16. Actual variant limits unverified.

## Status response fixture

FE FE <host> <tuner> 06 05 <output> <mode> <motor> <L:3 BCD> <C:2 BCD> <status> FD (16 bytes total). Output basic values 00 coax, 10 balanced, 80/90 bypass variants. Later external switch extensions are not verified; unknown codes retained and invalidate readiness. Mode 00 auto, 01 manual, 02 bypass. Motor byte bit 7 C commanded, 6 C moving, 4 L commanded, 3 L moving, 1 C direction, 0 L direction; reserved bits 5/2 clear per docs. Decode direction independently of moving. Status 00 stop commanded, 01 idle, 02 tuning, 03 no match, 04/05 match found at respective thresholds and memory saving, 06 recall/movement, 07 aborted/timeout. Unknown enum or contradictory mode/output never safe. Commanded stop is not observed physical stop.

## Detector response fixture

FE FE <host> <tuner> 06 06 <F-high:2 BCD> <R-high:2 BCD> <F-low:2 BCD> <R-low:2 BCD> FD (15 bytes total). Four relative detector readings, not watts. Tables label 0–1024 despite 10-bit description; preserve 1024 as ambiguous/saturated invalid for calibration/safety; reject >1024 as outside documented envelope. Preserve raw frame, counts, range, timestamp, validity. Do not infer detector response linearity, compute watts directly, mix range pairs, or apply square-root power ratio to raw counts without calibration. At zero forward or saturation no valid SWR. ACK FB (documented example) means acceptance only, not completed action. Unknown/negative responses never success.

Single outstanding read, no correlation ID on native frames. Echo, delayed response, timeout, unsolicited radio traffic and malformed data cannot refresh validity. Quarantine after ambiguous transactions; no blind retry or automatic reopen. Session generation and explicit approved recovery required. Firmware <=2.09 and external switch profiles remain unsupported until verified.
