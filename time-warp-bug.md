# Time Warp Bug

- Fixed in Liberty
  - [loopingcall: if a time drift to the future occurs, all timers will be blocked](https://bugs.launchpad.net/oslo.service/+bug/1450438)
- Goal: backport to Juno (downstream only)
- Reproduce in Juno:
  - Create Juno devstack
  - list services

    ```
$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:21
nova-cert        localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:24
nova-network     localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:27
nova-compute     localhost.localdomain                nova             enabled    :-)   2015-10-13 20:12:28
nova-scheduler   localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:20
nova-consoleauth localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:20
    ```
  - Change the date to the future:

    ```
[diana@localhost devstack]$ date
Tue Oct 13 15:22:19 CDT 2015
[diana@localhost devstack]$ date
Tue Oct 13 17:23:36 CDT 2015
    ```
