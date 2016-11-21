* Create 3 new security groups via Horizon (red, green, blue).

* List the three new security groups (red, green, blue):

```
$ openstack security group list
+----------------------+---------+----------------------+----------------------+
| ID                   | Name    | Description          | Project              |
+----------------------+---------+----------------------+----------------------+
| 06822717-8bc4-4964-9 | default | Default security     | c531ab03d1a049f3a549 |
| 588-b65351c264f6     |         | group                | f003c57ee61f         |
| 3653aae1-3ddd-43d8-b | red     |                      | 2cc8a61bd7ae442d9f8e |
| ea1-425b43d6512a     |         |                      | c97ec767d960         |
| 8fd71e58-cb18-479b-  | blue    |                      | 2cc8a61bd7ae442d9f8e |
| 8bc2-277e44f9c2a4    |         |                      | c97ec767d960         |
| 937cfccf-a6cb-4544   | default | Default security     | ba84bf9d8c354d7c80ba |
| -93ef-311406995d78   |         | group                | 9a303da70ddf         |
| f6890277-c585-4b5b-  | green   |                      | 2cc8a61bd7ae442d9f8e |
| acc6-0ff3d4e03d15    |         |                      | c97ec767d960         |
| f7298a0b-6660-40ed-  | default | Default security     | 2cc8a61bd7ae442d9f8e |
| b7c1-c720b6dc2407    |         | group                | c97ec767d960         |
+----------------------+---------+----------------------+----------------------+
```