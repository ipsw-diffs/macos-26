## Shared Screen Viewer

> `/System/Library/CoreServices/RemoteManagement/ARDAgent.app/Contents/Support/Shared Screen Viewer.app/Contents/MacOS/Shared Screen Viewer`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 744.4.105.4.0
-  __TEXT.__text: 0x1141a4
+  __TEXT.__text: 0x114414
   __TEXT.__auth_stubs: 0x24d0
   __TEXT.__objc_stubs: 0x197c0
   __TEXT.__objc_methlist: 0xdfb0
   __TEXT.__objc_classname: 0xd8c
   __TEXT.__objc_methname: 0x249ef
   __TEXT.__objc_methtype: 0x612f
-  __TEXT.__cstring: 0x29e6f
+  __TEXT.__cstring: 0x29ed7
   __TEXT.__const: 0x3360
-  __TEXT.__oslogstring: 0x15ed7
+  __TEXT.__oslogstring: 0x15f2e
   __TEXT.__gcc_except_tab: 0xd7c
   __TEXT.__ustring: 0x126
   __TEXT.__unwind_info: 0x26f8

   __DATA_CONST.__got: 0x9a0
   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__const: 0x15c8
-  __DATA_CONST.__cfstring: 0x7160
+  __DATA_CONST.__cfstring: 0x7180
   __DATA_CONST.__objc_classlist: 0x2e0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x1c8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 5250
+  Functions: 5252
   Symbols:   921
-  CStrings:  11577
+  CStrings:  11580
 
Functions:
~ sub_1000d5ea8 : 12480 -> 13000
+ sub_1000e9c14
+ sub_1000e9cd4
CStrings:
+ "0x%08x"
+ "RFBParseSupportListWithLength"
+ "Server protocol error - closing connection"
+ "Server protocol error - closing connection "
- "RFBParseSupportList"
```
