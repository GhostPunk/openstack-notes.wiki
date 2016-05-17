* Generic Questions
  - Should preallocate?
    - I think only the `create_from_image` case or both? [**BOTH**]
  - Should resize?
    - I think only the `create_from_image` case? **YES**
    - perhaps it should always be: `if size > cached_image.virtual_size:`? **YES**
  - Verify base size?
    - I think only the `create_from_image` case? **YES**
  - What about the original `os.access(self.path, os.W_OK)`? [**TODO**]
  - Locking?
  - Audit things Matt added that I removed [**TODO**]
  - What about `max_size` in the original? [**TODO**]

* base
  - What about this short circuit case in `Image.cache()`? Answer: assume the caller will only call these new methods when they actually want to create something. That is, feel free to ditch the abort logic.

   ```
        # If self.path doesn't exist or base doesn't exit...

        if not self.exists() or not os.path.exists(base):
            self.create_image(fetch_func_sync, base, size,
                              *args, **kwargs)
   ```

* nobacking
  - Example paths:

    ```
       NoBacking(instance, disk_name='disk')

       base: instances/_base/sha1-image-uuid
       path: instances/instance-uuid/disk
     target: instances/instance-uuid/disk
    ```
  - Locking [**TODO**]
  - Should `ensure_tree(self.path)`? Confirm correct: [**TODO**]
    - Before: no
    - After: no
    - Tested: [**TODO**]
  - Should `remove_path_on_error(self.path)`? Confirm correct: [**TODO**]
    - Before: sometimes 
    - After: yes **<---!!!**
    - Tested: [**TODO**]
  - Should `os.path.exists(self.path)` short circuit? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Verify base size? **YES**
  - Should resize? **YES** Does it? **YES**
    - When? Confirm correct: [**TODO**]
      - Before: `if size:`, plus `if size and size > self.get_disk_size` from `Image.cache()`
      - After: `if size and size > cached_image.virtual_size:` (`create_from_image` case only)
  - Should preallocate? **YES** Does it? **YES**
    - preallocate: maybe
    - _can_fallocate: maybe (inherited)
    - Tested: yes, but not full branch coverage
  - Matt's was quite different. Why? [**TODO**]
    - Especially the `libvirt_utils.create_image()` call
* qcow2
  - Locking [**TODO**]
  - Should `ensure_tree(self.path)`? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Should `remove_path_on_error(self.path)`? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Should `os.path.exists(self.path)` short circuit? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Verify base size? [**TODO**]
  - Should resize? **YES** Does it? [**TODO**]
    - When? Confirm correct: [**TODO**]
      - Before: 
      - After:  
  - Should preallocate? **YES** Does it? [**TODO**]
    - preallocate: maybe
    - _can_fallocate: maybe (inherited)
* lvm
  - Locking [**TODO**]
  - Should `ensure_tree(self.path)`? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Should `remove_path_on_error(self.path)`? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Should `os.path.exists(self.path)` short circuit? Confirm correct: [**TODO**]
    - Before: 
    - After: 
    - Tested: [**TODO**]
  - Verify base size? [**TODO**]
  - Should resize? **YES** Does it? [**TODO**]
    - When? Confirm correct: [**TODO**]
      - Before: 
      - After:  
  - Should preallocate? **NO**
    - preallocate: maybe **<--- dead?**
    - _can_fallocate: NO
* rbd
  - Example paths:

    ```
       Rbd(instance, disk_name='disk')

         base: instances/_base/sha1-image-uuid
         path: rbd:FakePool/instance-uuid_disk:id=FakeUser:conf=FakeConf
     rbd_name: instance-uuid_disk
    ```
  - Locking [**TODO**]
    - Note that the clone case has a nested `lock()` call, revisit that [**TODO**]
  - Should `ensure_tree(self.path)`?
    - I don't think so since it didn't before and they are not regular paths
  - Should `remove_path_on_error(self.path)`?
    - I don't think so since it didn't before and they are not regular paths
    - But! The clone case calls `remove_volume_on_error`. Should the `create_from_image` and `create_from_func` cases do that too? [**TODO**]
  - Should `os.path.exists(self.rbd_name)` short circuit? Confirm correct: [**TODO**]
    - Before: yes
    - After: no **<---!!!**
    - Tested: [**TODO**]
  - Verify base size? **YES**
  - Should resize? **YES** Does it? **YES**
    - When? Confirm correct: [**TODO**]
      - Before: `if size and size > self.get_disk_size` from `Rbd.create_image()`, plus `if size and size > self.get_disk_size` from `Image.cache()`
      - After:  `if size and size > cached_image.virtual_size:` (`create_from_image` case only)
      - What about the clone case? It does not resize, should it? [**TODO**]
  - Should preallocate? **NO**
    - preallocate: NO
    - _can_fallocate: NO
* ploop
  - Example paths:

    ```
       Ploop(instance, disk_name='disk')

       base: instances/_base/sha1-image-uuid
       path: instances/instance-uuid/disk
     target: instances/instance-uuid/disk/root.hds
    ```
  - Locking [**TODO**]
  - Should `ensure_tree(self.path)`? Confirm correct: [**TODO**]
    - Before: yes
    - After: yes
    - Tested: [**TODO**]
  - Should `remove_path_on_error(self.path)`? Confirm correct: [**TODO**]
    - Why the special remove function? [**TODO**]
    - Before: yes
    - After: yes
    - Tested: [**TODO**]
  - Should `os.path.exists(self.path)` short circuit? Confirm correct: [**TODO**]
    - Before: yes
    - After: no  **<---!!!**
    - Tested: [**TODO**]
  - Verify base size? **YES**
  - Should resize? **YES** Does it? **YES**
    - When? Confirm correct: [**TODO**]
      - Before: `if size:` from `Ploop.create_image()`, plus `if size and size > self.get_disk_size` from `Image.cache()`
      - After:  `if size is not None:` (`create_from_image` case only)
        - [**TODO**] Why the `not None`? Why not just always resize? Is size ever None or zero? Or why not always `if size and size > cached_image.virtual_size:`?
  - Should preallocate? **NO**
    - preallocate: NO
    - _can_fallocate: maybe (inherited)
    - But! There are preallocate unit tests for ploop... why? [**TODO**]
