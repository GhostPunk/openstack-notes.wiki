# Time Warp Bug

- Fixed in Liberty
  - [loopingcall: if a time drift to the future occurs, all timers will be blocked](https://bugs.launchpad.net/oslo.service/+bug/1450438)
- Goal: backport to Juno (downstream only)
- Reproduce in Juno:
  - Create Juno devstack