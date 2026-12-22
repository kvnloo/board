---
'@vercel/board': patch
---

Boards using the in-process scheduler (`postgres()` without a `scheduler`, and `local()`) now resume pending watcher and sync runs on the first call after a restart: due runs execute then, and retries still waiting get their timers back, without waiting for another event.
