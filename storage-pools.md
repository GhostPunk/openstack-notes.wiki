* What's a storage pool?

  > A <b>storage pool</b> is a quantity of storage set aside by an administrator, often a dedicated storage administrator, for use by virtual machines. Storage pools are divided into <b>storage volumes</b> either by the storage administrator or the system administrator, and the volumes are assigned to VMs as <b>block devices</b>.
  -- https://libvirt.org/storage.html

* Review storage pool specs & related patches:
  - [Persist libvirt instance storage metadata](https://review.openstack.org/#/c/302117)
  - [Use libvirt storage pools](https://review.openstack.org/#/c/310505)
  - [Migrate libvirt volumes](https://review.openstack.org/#/c/310538)
  - https://review.openstack.org/#/q/owner:mbooth%2540redhat.com+status:open

* The plan - three stages (from [Live Migration: Austin summit update](http://lists.openstack.org/pipermail/openstack-dev/2016-April/093538.html)):
  - Refactor the instance storage code
  - Adapt to use storage pools for the instance storage
  - Use storage pools to drive resize/migration

* Current code:
  - `Image.cache()`: https://github.com/openstack/nova/blob/8185dcb57e55f7579b60040649fcd0588177d714/nova/virt/libvirt/imagebackend.py#L217
    - Split `cache` method into 2 separate methods:
      - `create_from_image(image_id)`
      - `create_from_template(format, size)`
  - `BlockDeviceMapping`: https://github.com/openstack/nova/blob/8185dcb57e55f7579b60040649fcd0588177d714/nova/objects/block_device.py#L43
    - Add `driver_info` field to the `BlockDeviceMapping` object

* "Image" vs "Disk":
> An 'image' in this code refers either to the thing which glance stores, or an instance's disk. This is confusing in any case, and especially confusing when the word has both meanings in the same block of code, for example in create_image (which downloads a glance image and creates an instance disk, which it also calls an image). Image in the latter context has come about because that's what libvirt calls it. However, as it's overloaded in nova we should never have used it. At some point I'd like to rename these all to 'disk'. -- https://review.openstack.org/#/c/270998/