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