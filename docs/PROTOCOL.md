# Greybeard host protocol v1 — simulation only

ASCII JSON lines on stdin/stdout, request limit 512 bytes excluding newline; envelope v:1, id nonnegative integer, op, boot_id for session-bound operations. Responses v,id,ok,state,reason,boot_id,simulation:true. Reject duplicate keys, unknown fields, malformed types, oversize and unsupported version. Identical replay returns cached response without side effects; conflicting/evicted IDs rejected. Bounded cache and monotonic clock. Heartbeat only refreshes liveness.

| op | fields beyond envelope | behavior |
|---|---|---|
| hello/status | none | capabilities / snapshot |
| heartbeat | boot_id | liveness |
| read_status | boot_id | fixture query |
| read_power | boot_id | fixture query |
| context | boot_id,generation | invalidate match |
| prepare | boot_id | synthetic intent only |
| arm | boot_id | evaluate synthetic readiness |
| disarm | boot_id | revoke readiness |
| acknowledge | boot_id | safe explicit fault clear |

No raw command tunnel, real serial/network adapter, write commands or frequency/motion control in M1. Clock/observation/peer injection in-process test API only. Status exposes requested/commanded/observed, raw and decoded telemetry, observation age/validity, context, fault, motion, calibration ID, simulated permissions and reason. Reasons include OK, BAD_FRAME, BAD_BCD, BAD_STATE, UNSUPPORTED_PROFILE, UNKNOWN_STATUS, STALE, MOVING, MATCH_UNKNOWN, RF_UNKNOWN, INTERLOCK_OPEN, PEER_LOST, INTEGRATION_BLOCKED, UNCALIBRATED, TIMEOUT, REPLAY, FAULT_LATCHED. No unbounded queues. Distinct from manufacturer protocol.
