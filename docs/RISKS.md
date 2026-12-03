# Risk register

| ID | Hazard | Gate / mitigation |
|---|---|---|
| R01 | RTS holds processor reset and damages tuner | verified open Reset Enable, approved cable excluding reset |
| R02 | old bootloader motor-driver damage | preserve existing firmware; no upload |
| R03 | wrong L variant or ambiguous SET L | block writes; verify variant and encoding |
| R04 | movement or RF route change under power | independent inhibit/absence, qualified review |
| R05 | factory auto-tune or handshake initiates unwanted RF behavior | isolate radio handshake, verify configuration and side effects |
| R06 | QRO keyline absent or inadequate | actual hardware proof, independent exciter inhibit |
| R07 | recalled match or ACK treated as safe | observed current-context qualification |
| R08 | ADC saturation/incorrect scaling | preserve counts, independent calibrated monitoring |
| R09 | stale/echoed serial response, bus collision | dedicated link, strict session model and quarantine |
| R10 | excessive RF voltage, duty cycle, heating | measured load envelope, rated enclosure and qualified installation |
| R11 | unsafe PA bypass or analyzer exposure | joint architecture review; default blocked |
| R12 | public private data or unlicensed firmware | sanitized fixtures, no proprietary source, license decision |

All open, no hardware certification. Critical risks block physical commissioning.
