* Problem description:
> Currently the metadata service retrieves data unneccessarily from the conductor in at least two separate cases:
>
> 1. where the same data was already retrieved and cached by another metadata service worker running on the same node
> 
> 2. when a retrieval for that same data is already in flight
> 
> This unneccessary load on the conductor could be reduced by using a shared cache across all workers running on the same node, and recording when a retrieval for some URL is already in progress so that if that same data is requested again before the initial fetch has completed, then the subsequent request can simply await it's arrival in the shared cached as opposed to independently re-fetching it in parallel.

* Initial context:
  * Red Hat Bug #1302413 - [optimize metadata service caching logic to avoid unnecessary data retrieval from conductor](https://bugzilla.redhat.com/1302413)
  * Red Hat Bug #1244852 - [openstack-nova-api metadata service is surprisingly slow with memcached](https://bugzilla.redhat.com/show_bug.cgi?id=1244852)
  * Bug #1549814 - [Metadata caching is fundamentally broken](https://bugs.launchpad.net/nova/+bug/1549814)
  * Patch - [Don't use memcached for caching metadata for now](https://review.openstack.org/285530)
  * Patch - [Avoid parallel DB queries of identical metadata](https://review.openstack.org/#/c/285562/)
  * Commit - [Avoid lazy-loads in metadata requests](https://github.com/openstack/nova/commit/3a761270581d1ac61a3b4669c130d211f1ad5a17#diff-969229657f01b56c336e01497df732d7R1226)
  * Commit - [Replace conductor get_ec2_ids() with new Instance.ec2_ids attribute](https://github.com/openstack/nova/commit/cc41015d463e11ac11bbaaac0b5c441329dc5f0b#diff-567f52edc17aff6c473d69c341a4cb0cR513)
  * "I think that not stashing the whole instance in the cache is probably a reasonable change to make, although I wouldn't prioritize it unless there's something compelling" --irc

* What is the metadata service?
> Compute uses a metadata service for virtual machine instances to retrieve instance-specific data. The metadata service supports two sets of APIs: an OpenStack metadata API and an EC2-compatible API. http://docs.openstack.org/admin-guide-cloud/compute-networking-nova.html#metadata-service

* What is config-drive?
  > You can configure OpenStack to write metadata to a special configuration drive that attaches to the instance when it boots. The instance can mount this drive and read files from it to get information that is normally available through the metadata service. http://docs.openstack.org/user-guide/cli_config_drive.html

* What is the metadata test coverage like at the moment?
    ```
Coverage for nova/api/metadata/__init__.py : 100%
Coverage for nova/api/metadata/base.py : 90%
Coverage for nova/api/metadata/handler.py : 88%
Coverage for nova/api/metadata/password.py : 90%
Coverage for nova/api/metadata/vendordata_json.py : 58%
Coverage for nova/api/openstack/compute/image_metadata.py : 92%
    ```
* Debug devstack/metadata service
  - http://blog.oddbit.com/2014/01/14/direct-access-to-nova-metadata/

* Play with the metadata service on devstack for the first time:
  
    ```
[diana@localhost devstack]$ cat local.conf 

...

[[post-config|$NOVA_CONF]]
[DEFAULT]
enabled_apis=metadata
    ```

    ```
$ curl http://0.0.0.0:8775
1.0
2007-01-19
2007-03-01
2007-08-29
2007-10-10
2007-12-15
2008-02-01
2008-09-01
2009-04-04



    ``` 