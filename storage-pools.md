* What's a storage pool?

  > A <b>storage pool</b> is a quantity of storage set aside by an administrator, often a dedicated storage administrator, for use by virtual machines. Storage pools are divided into <b>storage volumes</b> either by the storage administrator or the system administrator, and the volumes are assigned to VMs as <b>block devices</b>.
  -- https://libvirt.org/storage.html

* Review storage pool spces:
  - [Persist libvirt instance storage metadata](https://review.openstack.org/#/c/302117)
  - [Use libvirt storage pools](https://review.openstack.org/#/c/310505)
  - [Migrate libvirt volumes](https://review.openstack.org/#/c/310538)

* Where is the storage pool code in nova"?