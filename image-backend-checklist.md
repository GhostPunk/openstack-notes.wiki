* checklist
  - Should preallocate?
    - create_from_func?
    - create_from_image?
  - Should resize?
    - create_from_func? NO
    - create_from_image? YES


* nobacking
  - Should preallocate? **YES** Does it? [**TODO**]
    - preallocate: maybe
    - _can_fallocate: maybe (inherited)
* qcow2
  - Should preallocate? **YES** Does it? [**TODO**]
    - preallocate: maybe
    - _can_fallocate: maybe (inherited)
* lvm
  - Should preallocate? **NO**
    - preallocate: maybe <--- dead?
    - _can_fallocate: NO
* rbd
  - Should preallocate? **NO**
    - preallocate: NO
    - _can_fallocate: NO
* ploop
  - Should preallocate? **NO**
    - preallocate: NO
    - _can_fallocate: maybe (inherited)
