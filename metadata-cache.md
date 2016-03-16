* Initial context:
  * Red Hat Bug #1302413 - [optimize metadata service caching logic to avoid unnecessary data retrieval from conductor](https://bugzilla.redhat.com/1302413)
  * Red Hat Bug #1244852 - [openstack-nova-api metadata service is surprisingly slow with memcached](https://bugzilla.redhat.com/show_bug.cgi?id=1244852)
  * Bug #1549814 - [Metadata caching is fundamentally broken](https://bugs.launchpad.net/nova/+bug/1549814)
  * Patch - [Don't use memcached for caching metadata for now](https://review.openstack.org/285530)
  * Patch - [Avoid parallel DB queries of identical metadata](https://review.openstack.org/#/c/285562/)
