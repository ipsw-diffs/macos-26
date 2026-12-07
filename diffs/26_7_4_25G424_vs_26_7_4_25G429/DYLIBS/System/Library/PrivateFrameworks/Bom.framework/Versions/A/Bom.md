## Bom

> `/System/Library/PrivateFrameworks/Bom.framework/Versions/A/Bom`

```diff

 277.5.0.0.0
-  __TEXT.__text: 0x61258
+  __TEXT.__text: 0x6180c
   __TEXT.__auth_stubs: 0x1a20
-  __TEXT.__cstring: 0x13e71
+  __TEXT.__cstring: 0x13e9a
   __TEXT.__const: 0x1738
   __TEXT.__oslogstring: 0x10b9
   __TEXT.__unwind_info: 0xb70

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libbz2.1.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1118
-  Symbols:   1598
-  CStrings:  2503
+  Functions: 1120
+  Symbols:   1600
+  CStrings:  2504
 
Symbols:
+ __verifyPathIsEncapsulated
+ _path_is_within_root
Functions:
~ __BOMFileDirectRead : 948 -> 972
~ _BOMPKZipReadLocalHeader : 1096 -> 1116
~ __checkForDestinationConflict : 696 -> 872
~ _BOMPKZipReadCentralHeader : 708 -> 728
~ _parse_entry_pkzip : 5356 -> 5484
~ _create_entry_filesystem : 6900 -> 7168
+ _path_is_within_root
~ _BOMBomHLIndexGet : 236 -> 276
~ __BOMCopierCopyFromPKZip : 2440 -> 2416
+ __verifyPathIsEncapsulated
~ __copyDataFork : 6480 -> 6720
~ _BOMCPIOReadHeader : 564 -> 576
~ _BOMCPIOSeek : 260 -> 264
~ _parse_copier_options : 12204 -> 12244
CStrings:
+ "Nov 20 2026"
+ "PKZip file name contains an embedded NUL"
- "Nov  8 2026"
```
