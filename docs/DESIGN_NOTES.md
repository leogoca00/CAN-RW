# Design Notes — can-rw

> Engineering decisions, trade-offs, and open questions.

**Author:** leogoca
**Project:** can-rw
**Date:** 2026-05-11

---

## Architecture Overview

_Describe the high-level system architecture here._

```
[Block A] ──SPI──► [MCU] ──UART──► [Host PC]
                      │
                     I²C
                      │
                   [Sensor]
```

---

## Design Decisions

### Decision 1: _Title_

**Context:** _Why did this decision arise?_
**Options considered:**
- Option A — pros / cons
- Option B — pros / cons

**Decision:** _What was chosen and why._
**Trade-offs:** _What was accepted or sacrificed._

---

## Open Questions

- [ ] _Question 1_
- [ ] _Question 2_

---

## Component Selection

| Reference | Component | Reason |
|-----------|-----------|--------|
| U1 | _Part number_ | _Justification_ |

---

## PCB Layout Notes

- _Placement constraints_
- _Sensitive traces_
- _Thermal considerations_

---

## Test Points & Debug

- _How to verify power rails_
- _Debug connector usage_

---

*Keep this document updated as the design evolves.*
