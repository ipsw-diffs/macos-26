## libAppleArchive.dylib

> `/usr/lib/libAppleArchive.dylib`

```diff

 450.160.2.700.1
-  __TEXT.__text: 0x833b8
+  __TEXT.__text: 0x83470
   __TEXT.__auth_stubs: 0xfa0
-  __TEXT.__cstring: 0x14308
+  __TEXT.__cstring: 0x1433d
   __TEXT.__const: 0x960
   __TEXT.__oslogstring: 0x31
   __TEXT.__unwind_info: 0xd40

   - /usr/lib/liblzma.5.dylib
   Functions: 1069
   Symbols:   1310
-  CStrings:  2899
+  CStrings:  2901
 
Symbols:
+ __qtn_file_init_with_fd
- __qtn_file_init_with_path
Functions:
~ _AAExtractArchiveOutputStreamSetQuarantine : 200 -> 384
CStrings:
+ "extractStreamSetQuarantine"
+ "qtn_file_init_with_fd: %d"
```
