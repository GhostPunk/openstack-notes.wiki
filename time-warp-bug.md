# Time Warp Bug

- Fixed in Liberty
  - [loopingcall: if a time drift to the future occurs, all timers will be blocked](https://bugs.launchpad.net/oslo.service/+bug/1450438)
- Backport to Juno (downstream only)
- Reproduce:
  - Create Juno devstack