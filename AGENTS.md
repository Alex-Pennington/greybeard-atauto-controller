# Standing coding-agent directives

Read HANDOFF.md and all docs first. Work on a feature branch from main; M1 only unless owner explicitly authorizes another milestone. Trace requirements to tests, report actual results, commands, decisions, limitations and commit SHA. Do not merge, release or deploy without approval.

M1 is offline host simulation only: no real serial/USB enumeration, GPIO, network services, radios, tuner, amplifier, station or test stand. Use mock byte transport, synthetic status and fake monotonic clock. No physical commands, firmware flashing/readback, bootloader access, memory erasure, homing, antenna switching or transmitter control. Preserve existing Kessler firmware and hardware.

Do not infer installed revision, inductor variant, serial settings, jumper configuration, keyline availability, detector calibration or power limits. Never equate ACK, idle motor, recalled position or match flag to independent proof of safe RF. Unknown, stale or contradictory observations inhibit. No autonomous transmission, tuning carrier, channel following, retry, rearm or fault recovery by project code. Factory automatic tuning is a separate behavior to characterize and contain before integration.

Keep private station profiles, unit serial, actual frequencies, payloads and proprietary firmware out of Git. Do not modify companion repos. Use bounded parsers, explicit units and deterministic fixtures. Stop physical work at unresolved safety conflicts. No claims of tests passed unless executed.
