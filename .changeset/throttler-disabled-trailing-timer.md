---
'@tanstack/pacer': patch
---

`Throttler` now drops a trailing call when it is disabled at the moment the trailing timer fires, the same way `setOptions({ enabled: false })` does. Before, the stale timer blocked every later trailing call after the throttler was enabled again, and `flush()` could still run the dropped call.
