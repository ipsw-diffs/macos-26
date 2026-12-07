## fsck_hfs

> `/System/Library/Filesystems/hfs.fs/Contents/Resources/fsck_hfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

 715.160.9.704.7
-  __TEXT.__text: 0x30054
+  __TEXT.__text: 0x30098
   __TEXT.__auth_stubs: 0x7c0
   __TEXT.__const: 0x111c
-  __TEXT.__cstring: 0x6f96
+  __TEXT.__cstring: 0x6fe3
   __TEXT.__unwind_info: 0x518
   __DATA_CONST.__auth_got: 0x3e0
   __DATA_CONST.__got: 0x50

   - /usr/lib/libSystem.B.dylib
   Functions: 481
   Symbols:   139
-  CStrings:  793
+  CStrings:  794
 
Functions:
~ sub_10000bf7c : 1048 -> 1116
CStrings:
+ "\tfirst link EA attrData has an invalid attribute size of %u for dirinode=%u\n"
```
