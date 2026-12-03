# Development roadmap

| Milestone | Deliverable | Gate |
|---|---|---|
| M0 | Design baseline and handoff | owner review |
| M1 / v0.1.0 | Offline native codec, simulator, policy and tests | T01–T20 pass; no hardware |
| M2 / v0.2.0 | Actual hardware/firmware inventory, dedicated serial interface design | reset jumper/cable and isolated no-RF review |
| M3 / v0.3.0 | Owner-supervised read-only serial characterization | verified profile and native status/power response traces |
| M4 / v0.4.0 | Calibration, telemetry display and optional independently reviewed manual control | actual measurements; no ambiguous command; separate approval |
| M5 / v0.5.0 | Synthetic joint integration then independently reviewed physical architecture | bypass conflict and native auto-tune/handshake containment resolved |
| M6 / v1.0.0 | Qualified operator-supervised release | evidence, safety review, installation and owner approval |

Backlog: M1-01 framing/BCD and fixtures; M1-02 mock sessions/observation model; M1-03 readiness/fault invariants; M1-04 protocol and tests; M2-01 inventory/reset protection; M3-01 read-only evidence; M4-01 detector calibration; M4-02 optional command review; M5-01 joint contract; M6-01 signoff. Each gate records actual results, limitations, traceability and SHA. No schedule promised. All later milestones require separate authorization.
