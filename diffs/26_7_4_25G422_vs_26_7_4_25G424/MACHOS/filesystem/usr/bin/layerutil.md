## layerutil

> `/usr/bin/layerutil`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-975.2.0.0.0
-  __TEXT.__text: 0x985f4
+975.3.0.0.0
+  __TEXT.__text: 0x98818
   __TEXT.__auth_stubs: 0x21d0
   __TEXT.__objc_stubs: 0xbd60
   __TEXT.__objc_methlist: 0x7c30

   __TEXT.__objc_methname: 0x1208e
   __TEXT.__objc_classname: 0x1163
   __TEXT.__objc_methtype: 0x43e8
-  __TEXT.__cstring: 0xfd07
+  __TEXT.__cstring: 0xfeb7
   __TEXT.__dlopen_cstrs: 0x4f
   __TEXT.__oslogstring: 0x28
   __TEXT.__swift5_typeref: 0x84

   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift5_proto: 0x10
   __TEXT.__swift5_types: 0x24
-  __TEXT.__unwind_info: 0x2a50
+  __TEXT.__unwind_info: 0x2a58
   __DATA_CONST.__auth_got: 0x1100
   __DATA_CONST.__got: 0x5a8
   __DATA_CONST.__auth_ptr: 0xb0

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 4188
+  Functions: 4190
   Symbols:   735
-  CStrings:  5234
+  CStrings:  5239
 
CStrings:
+ "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *, u_int32_t)"
+ "CoreUI: %s buffer (%u bytes) is too small for the ATE data header"
+ "CoreUI: %s declared sizes (compressed %u, uncompressed %u) do not fit in the buffer (%zu bytes)"
+ "CoreUI: %s embedded image width (%u) exceeds allocated buffer (%zu rowbytes)"
+ "CoreUI: CSI image index %u (offset %u) or its data is outside the rendition data: '%@'"
+ "CoreUI: CSI image index %u or its data is outside the rendition data: '%@'"
+ "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t, u_int32_t)"
- "CFDataRef CUIATECompressedDataFromBuffer(const u_int8_t *, int, uint32_t *, uint32_t *, uint32_t *, uint32_t *, uint32_t *, CFBooleanRef *)"
- "_Bool CUIExpandATECompressedDataIntoBuffer(const u_int8_t *, _Bool, u_int8_t *, enum CSIPixelFormat, size_t)"
```
