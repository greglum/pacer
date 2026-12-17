---
'@tanstack/pacer-lite': patch
---

Fix `LiteThrottler` and `liteThrottle` with `leading: false` and `trailing: true` running the first call right away instead of waiting the full `wait` period.
