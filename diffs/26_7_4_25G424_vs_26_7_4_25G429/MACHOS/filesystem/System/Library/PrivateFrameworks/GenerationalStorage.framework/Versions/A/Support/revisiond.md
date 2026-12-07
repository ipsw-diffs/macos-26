## revisiond

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/Support/revisiond`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 397.120.2.705.2
-  __TEXT.__text: 0x3685c
+  __TEXT.__text: 0x36abc
   __TEXT.__auth_stubs: 0xfc0
-  __TEXT.__objc_stubs: 0x3b60
-  __TEXT.__objc_methlist: 0x15bc
+  __TEXT.__objc_stubs: 0x3b80
+  __TEXT.__objc_methlist: 0x15cc
   __TEXT.__const: 0x278
   __TEXT.__gcc_except_tab: 0x6dc
   __TEXT.__cstring: 0x64f5
-  __TEXT.__objc_methname: 0x417f
-  __TEXT.__oslogstring: 0x36fa
+  __TEXT.__objc_methname: 0x41a1
+  __TEXT.__oslogstring: 0x375c
   __TEXT.__objc_classname: 0x1df
   __TEXT.__objc_methtype: 0x15c6
-  __TEXT.__unwind_info: 0xac8
+  __TEXT.__unwind_info: 0xad0
   __DATA_CONST.__auth_got: 0x7f0
   __DATA_CONST.__got: 0x2a0
   __DATA_CONST.__const: 0x1348

   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x28
   __DATA.__objc_const: 0x32d0
-  __DATA.__objc_selrefs: 0x11e8
+  __DATA.__objc_selrefs: 0x11f0
   __DATA.__objc_ivar: 0x1f8
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x498

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 1033
+  Functions: 1034
   Symbols:   351
-  CStrings:  1832
+  CStrings:  1834
 
Functions:
~ sub_100016914 : 816 -> 1128
+ sub_1000290a4
CStrings:
+ "17:46:44"
+ "Nov 20 2026"
+ "[ERROR] refusing type5 read for fsid %llu fileid %llu: %s is not under a managed generation tree\n"
+ "isPathUnderManagedGenerationTree:"
- "21:43:29"
- "Nov  8 2026"
```
