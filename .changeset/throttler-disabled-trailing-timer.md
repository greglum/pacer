---
'@tanstack/pacer': patch
---

`Throttler` runs trailing calls again after it is disabled and enabled. A trailing timer that fired while the throttler was disabled was never cleared, so later calls could not schedule a new one.
