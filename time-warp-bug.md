# Time Warp Bug

- Fixed in Liberty
  - [loopingcall: if a time drift to the future occurs, all timers will be blocked](https://bugs.launchpad.net/oslo.service/+bug/1450438)
  - [oslo changes](https://github.com/openstack/oslo.service/commit/bc2fb3d21ac3053fa5d1d8b81bf30694840bd488)
- Goal: backport to Juno (downstream only)
- Reproduce in Juno:
  - Create Juno DevStack
  - list services (Note the `State` column is `:-)` for all services)

    ```
$ date
Tue Oct 13 15:10:19 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:21
nova-cert        localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:24
nova-network     localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:27
nova-compute     localhost.localdomain                nova             enabled    :-)   2015-10-13 20:12:28
nova-scheduler   localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:20
nova-consoleauth localhost.localdomain                internal         enabled    :-)   2015-10-13 20:12:20
    ```
  - Change the date to the future (Note the `State` column is `:-)` for all services)

    ```
$ date
Tue Oct 13 17:23:36 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    :-)   2015-10-13 22:25:01
nova-cert        localhost.localdomain                internal         enabled    :-)   2015-10-13 22:25:01
nova-network     localhost.localdomain                internal         enabled    :-)   2015-10-13 22:25:01
nova-compute     localhost.localdomain                nova             enabled    :-)   2015-10-13 22:25:01
nova-scheduler   localhost.localdomain                internal         enabled    :-)   2015-10-13 22:25:01
nova-consoleauth localhost.localdomain                internal         enabled    :-)   2015-10-13 22:25:01
    ```
  - Change the date back (Note the `State` column is `XXX` for all services)
    ```
$ date
Tue Oct 13 15:28:25 CDT 2015
$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    XXX   2015-10-13 22:28:01
nova-cert        localhost.localdomain                internal         enabled    XXX   2015-10-13 22:28:01
nova-network     localhost.localdomain                internal         enabled    XXX   2015-10-13 22:28:01
nova-compute     localhost.localdomain                nova             enabled    XXX   2015-10-13 22:28:01
nova-scheduler   localhost.localdomain                internal         enabled    XXX   2015-10-13 22:28:01
nova-consoleauth localhost.localdomain                internal         enabled    XXX   2015-10-13 22:28:01

2015-10-13 15:28:51.023 DEBUG nova.servicegroup.drivers.db [req-3d8f32c3-baf3-46fc-a572-bd286bd16e84 None None] Seems service is down. Last heartbeat was 2015-10-13 22:28:01. Elapsed time is -7149.976574 from (pid=29718) is_up /opt/stack/nova/nova/servicegroup/drivers/db.py:75
    ```
- Does this bug happen on nova master?
```

```
