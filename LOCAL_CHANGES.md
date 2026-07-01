# ESP-Modbus Local Changes

This document tracks all modifications in this fork beyond the upstream
[espressif/esp-modbus](https://github.com/espressif/esp-modbus) repository.

## Upstream Baseline

- **Upstream commit**: `a294764` (`origin/master`)
- **Fork branch**: `feature/modbus-runtime-fixes`
- **Project**: SWS Device ESP32-S3

---

## Commit 1: Transaction ID Race Fix

| Field | Value |
|-------|-------|
| **Commit** | `fddae35` |
| **Type** | Production bug fix |
| **Scope** | `freemodbus/port/portevent_m.c` |

### What
Moved `xTransactionId` assignment from event-dequeue time
(`xMBMasterPortEventGet`) to event-post time (`xMBMasterPortEventPost`).

### Why
The upstream code has a TOCTOU (Time-of-Check-Time-of-Use) race:
between when an event is posted to the queue and when it's dequeued,
a new transaction can start and overwrite the global `xTransactionID`.
The dequeue would then attribute the wrong transaction ID to the
event, causing:
- Legitimate responses being dropped
- Timeout/error callbacks firing for the wrong transaction
- Spurious "Drop data received outside of transaction" log messages

### Production impact
Prevents misattributed Modbus events under concurrent transaction load.
This is a correctness fix — without it, the Modbus master can silently
lose response data or fire error callbacks for the wrong transaction.

### Upstream PR candidate
**Yes**. This is a genuine bug in the upstream code that affects any
multi-threaded use of the Modbus master stack.

---

## Commit 2: Response Timeout Tuning

| Field | Value |
|-------|-------|
| **Commit** | `9c640ba` |
| **Type** | Project policy / tuning |
| **Scope** | `freemodbus/port/port.h` |

### What
Reduced `MB_MAX_RESPONSE_TIME_MS` from 5000 to 2000.

### Why
The application's `MODBUS_TIMEOUT_MS` (defined in `main/common/modbus.h`)
already provides a shorter timeout for the end-to-end Modbus operation.
A 5-second internal timeout was unnecessarily conservative for the
relay-control use case where typical responses are <200ms.
Reducing to 2s allows faster recovery from hung operations.

### Production impact
Modbus API calls will block for at most 2s (instead of 5s) when the
resource semaphore is contended. This improves system responsiveness
under fault conditions.

### Upstream PR candidate
**Possible** — could be upstreamed as a Kconfig option
(`CONFIG_FMB_MAX_RESPONSE_TIME_MS`). The raw value change alone would
be a judgement call for upstream maintainers.

---

## Commit 3: Master Hard Reset Helper

| Field | Value |
|-------|-------|
| **Commit** | `d073345` |
| **Type** | Building block (currently unused) |
| **Scope** | `freemodbus/port/portevent_m.c`, `freemodbus/modbus/include/mbport.h` |

### What
Added `vMBMasterHardReset()` function that flushes the event queue,
force-releases the resource semaphore, clears event group bits,
resets transaction ID, and resets error type.

### Why
Prepared as a recovery primitive for the Modbus master stack when it
gets into a wedged state (stale events, held semaphore, stuck
transaction ID). Designed to be called after `eMBMasterDisable()`
and before `eMBMasterEnable()` as part of a recovery sequence.

### Current status
**DEAD CODE** — `vMBMasterHardReset()` has no callers in the project.
It was prepared ahead of the integration point. The function itself is
correctly implemented, but the call site was never committed.

### Production impact
Zero. Function is defined but never invoked.

### Upstream PR candidate
**Depends** — the function is clean and could be useful upstream,
but would need justification with a concrete use case.

---

## Maintenance Notes

### Adding upstream changes
```bash
cd components/esp-modbus
git fetch upstream
git merge upstream/master
```

### Replacing with official esp-modbus
If upstream accepts the transaction ID fix, this branch can be
repointed to the official repository with the fix included:
```bash
git remote set-url origin https://github.com/espressif/esp-modbus.git
cd /path/to/main/project
git submodule sync
```

### Build impact
All changes are compile-time only. No new allocations, no new
tasks, no new OS primitives. No flash footprint increase beyond
the ~100 bytes of code added.
