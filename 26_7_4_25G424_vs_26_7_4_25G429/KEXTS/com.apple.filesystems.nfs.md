## com.apple.filesystems.nfs

> `com.apple.filesystems.nfs`

```diff

 343.160.4.704.4
-  __TEXT.__cstring: 0x9cb5
+  __TEXT.__cstring: 0x9d0d
   __TEXT.__const: 0x39c
-  __TEXT_EXEC.__text: 0x9d350
+  __TEXT_EXEC.__text: 0x9d3e4
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xf00
   __DATA.__common: 0xee4

   __DATA_CONST.__kalloc_var: 0x320
   Functions: 1002
   Symbols:   1617
-  CStrings:  1158
+  CStrings:  1159
 
Functions:
~ _nfs_vnop_remove : 2168 -> 2316
CStrings:
+ "nfs_vnop_remove: server returned a directory for %.*s [name %s, np 0x%lx, inode %llu] \n"
```
