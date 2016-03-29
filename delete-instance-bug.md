* What happens to the instance in the database when a [keystoneclient ConnectionRefused](https://github.com/openstack/python-keystoneclient/blob/8e9a810ebc3466ca7eb8505f74323b740de3d295/keystoneclient/session.py#L449) exception is raised [here](https://github.com/openstack/nova/blob/1906aa421433713c2719dcd1ce57c541fb46fbd2/nova/compute/manager.py#L2355)?
  - compute manager, do_terminate_instance, delete_instance, shutdown_instance, volume_api.detach
  - The instance in the database will indeed be stuck in the deleting task state (nova bug)
  - Perhaps the terminate_connection contract in cinderclient changed (cinder bug)?
  - Perhaps it's inheriting the keystone error by mistake?
  - Where does ClientException appear? https://github.com/openstack/python-cinderclient/search?utf8=%E2%9C%93&q=ClientException
  - Where is ClientException raised? https://github.com/openstack/python-cinderclient/blob/635b14b058505e8e17ad8dbcfbf8c2a245b2dc5f/cinderclient/client.py#L306
  - Related? "Use adapter from keystoneclient" (Aug 25, 2014) https://github.com/openstack/python-cinderclient/commit/84af49ce97f481731939344c9c45752ea62db5af
  - Related? "Allow cinderclient to handle exception response" (April 6, 2015) https://review.openstack.org/#/c/166351/
  - Fixed in master? Bug was reported in Juno which was released around Oct 16, 2014.
  - Hmmm: https://specs.openstack.org/openstack/cinder-specs/specs/liberty/implement-force-detach-for-safe-cleanup.html
  - Reproduce:
    - Create instance via dashboard:
    ```
$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| 76eea290-5523-40ff-8ca5-90a19cb4d7e2 | instance-1 | ACTIVE | -          | Running     | private=10.0.0.2 |
+--------------------------------------+------------+--------+------------+-------------+------------------+
    ```

     - Create volume via dashboard:
     ```
$ cinder list
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+
|                  ID                  |   Status  |   Name   | Size | Volume Type | Bootable | Attached to |
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+
| 971c61ce-fa14-4749-9646-8b2f441ea3b8 | available | volume-1 |  1   | lvmdriver-1 |  false   |             |
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+
     ```    

     - Attach volume to instance:
     ```
$ nova volume-attach 76eea290-5523-40ff-8ca5-90a19cb4d7e2 971c61ce-fa14-4749-9646-8b2f441ea3b8
+----------+--------------------------------------+
| Property | Value                                |
+----------+--------------------------------------+
| device   | /dev/vdb                             |
| id       | 971c61ce-fa14-4749-9646-8b2f441ea3b8 |
| serverId | 76eea290-5523-40ff-8ca5-90a19cb4d7e2 |
| volumeId | 971c61ce-fa14-4749-9646-8b2f441ea3b8 |
+----------+--------------------------------------+
     ``` 

     - Delete instance (success):
     ```
$ nova delete 76eea290-5523-40ff-8ca5-90a19cb4d7e2
Request to delete server 76eea290-5523-40ff-8ca5-90a19cb4d7e2 has been accepted.
[diana@localhost devstack]$ nova list
+----+------+--------+------------+-------------+----------+
| ID | Name | Status | Task State | Power State | Networks |
+----+------+--------+------------+-------------+----------+
+----+------+--------+------------+-------------+----------+
     ```

     - Create another instance and attach the volume:
     ```
$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| 51d9efbe-056e-4061-87ee-40ebdc78bc22 | instance-2 | ACTIVE | -          | Running     | private=10.0.0.3 |
+--------------------------------------+------------+--------+------------+-------------+------------------+

$ cinder list
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+
|                  ID                  |   Status  |   Name   | Size | Volume Type | Bootable | Attached to |
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+
| 971c61ce-fa14-4749-9646-8b2f441ea3b8 | available | volume-1 |  1   | lvmdriver-1 |  false   |             |
+--------------------------------------+-----------+----------+------+-------------+----------+-------------+

$ nova volume-attach 51d9efbe-056e-4061-87ee-40ebdc78bc22 971c61ce-fa14-4749-9646-8b2f441ea3b8
+----------+--------------------------------------+
| Property | Value                                |
+----------+--------------------------------------+
| device   | /dev/vdb                             |
| id       | 971c61ce-fa14-4749-9646-8b2f441ea3b8 |
| serverId | 51d9efbe-056e-4061-87ee-40ebdc78bc22 |
| volumeId | 971c61ce-fa14-4749-9646-8b2f441ea3b8 |
+----------+--------------------------------------+
     ```

     - DevStack screen:

     ```
$ screen -ls
There is a screen on:
	11460.stack	(Detached)
1 Socket in /var/run/screen/S-diana.
$ screen -r 11460.stack
     ```

     - Bring down the cinder API via screen (`c-api`):

     - This should now fail:
     ```
$ cinder list
ERROR: Unable to establish connection to http://192.168.122.8:8776/v2/1dafdc28eced46bea0b4ef3fd1a19954/volumes/detail
     ```

     - What happens when we delete the instance with the cinder API down?
     ```
$ nova delete 51d9efbe-056e-4061-87ee-40ebdc78bc22
Request to delete server 51d9efbe-056e-4061-87ee-40ebdc78bc22 has been accepted.

[diana@localhost devstack]$ nova list
+--------------------------------------+------------+--------+------------+-------------+------------------+
| ID                                   | Name       | Status | Task State | Power State | Networks         |
+--------------------------------------+------------+--------+------------+-------------+------------------+
| 51d9efbe-056e-4061-87ee-40ebdc78bc22 | instance-2 | ERROR  | -          | Running     | private=10.0.0.3 |
+--------------------------------------+------------+--------+------------+-------------+------------------+
     ```

     - Reset the instance state back to `ACTIVE`:
     ```
$ nova reset-state --active 51d9efbe-056e-4061-87ee-40ebdc78bc22
Reset state for server 51d9efbe-056e-4061-87ee-40ebdc78bc22 succeeded; new state is active

$ nova list
+--------------------------------------+------------+--------+------------+-------------+----------+
| ID                                   | Name       | Status | Task State | Power State | Networks |
+--------------------------------------+------------+--------+------------+-------------+----------+
| 51d9efbe-056e-4061-87ee-40ebdc78bc22 | instance-2 | ACTIVE | -          | NOSTATE     |          |
+--------------------------------------+------------+--------+------------+-------------+----------+ 
     ```

