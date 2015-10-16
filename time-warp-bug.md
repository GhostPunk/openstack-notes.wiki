# Time Warp Bug

- Changes in Liberty
  - [loopingcall: if a time drift to the future occurs, all timers will be blocked](https://bugs.launchpad.net/oslo.service/+bug/1450438)
  - [oslo changes](https://github.com/openstack/oslo.service/commit/bc2fb3d21ac3053fa5d1d8b81bf30694840bd488)
- [Oslo/blueprints/time monotonic](https://wiki.openstack.org/wiki/Oslo/blueprints/time_monotonic)
- [time.sleep is affected by eventlet.monkey_patch()](http://lists.openstack.org/pipermail/openstack-dev/2014-March/029340.html)
- [PEP 0418 -- Add monotonic time, performance counter, and process time functions](https://www.python.org/dev/peps/pep-0418/)
- [Understanding Eventlet Hubs](http://eventlet.net/doc/hubs.html)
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
- Does this bug happen on nova master? Yes, it looks like it.
```
----------> clean devstack (master), nova at commit e55130a8d6eb348b004d0c1ee0b39b94c2e0b4b5

$ date
Wed Oct 14 17:27:23 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    :-)   2015-10-14 22:27:36
nova-cert        localhost.localdomain                internal         enabled    :-)   2015-10-14 22:27:29
nova-network     localhost.localdomain                internal         enabled    :-)   2015-10-14 22:27:33
nova-scheduler   localhost.localdomain                internal         enabled    :-)   2015-10-14 22:27:35
nova-consoleauth localhost.localdomain                internal         enabled    :-)   2015-10-14 22:27:31
nova-compute     localhost.localdomain                nova             enabled    :-)   2015-10-14 22:27:36

----------> move clock ahead 2 hours

$ date
Wed Oct 14 19:28:08 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    :-)   2015-10-15 00:28:21
nova-cert        localhost.localdomain                internal         enabled    :-)   2015-10-15 00:28:21
nova-network     localhost.localdomain                internal         enabled    :-)   2015-10-15 00:28:21
nova-scheduler   localhost.localdomain                internal         enabled    :-)   2015-10-15 00:28:20
nova-consoleauth localhost.localdomain                internal         enabled    :-)   2015-10-15 00:28:21
nova-compute     localhost.localdomain                nova             enabled    :-)   2015-10-15 00:28:21

----------> move clock back to the actual time

$ date
Wed Oct 14 17:29:54 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-cert        localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-network     localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-scheduler   localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:50
nova-consoleauth localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-compute     localhost.localdomain                nova             enabled    XXX   2015-10-15 00:28:51

----------> Note that `Status` is `XXX` for all services above

$ date
Wed Oct 14 17:39:25 CDT 2015

$ nova-manage service list
Binary           Host                                 Zone             Status     State Updated_At
nova-conductor   localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-cert        localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-network     localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-scheduler   localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:50
nova-consoleauth localhost.localdomain                internal         enabled    XXX   2015-10-15 00:28:51
nova-compute     localhost.localdomain                nova             enabled    XXX   2015-10-15 00:28:51

----------> Also note that the heartbeats have stopped altogether (see `Updated_At` above) 
```
