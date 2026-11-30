## CoreUI

> `/System/Library/PrivateFrameworks/CoreUI.framework/Versions/A/CoreUI`

```diff

-975.2.0.0.0
-  __TEXT.__text: 0x1093c8
+975.3.0.0.0
+  __TEXT.__text: 0x1095ec
   __TEXT.__auth_stubs: 0x2f80
   __TEXT.__delay_stubs: 0x140
   __TEXT.__delay_helper: 0xa4
   __TEXT.__objc_methlist: 0xb488
   __TEXT.__const: 0x9308
   __TEXT.__gcc_except_tab: 0x1a30
-  __TEXT.__cstring: 0x2b653
+  __TEXT.__cstring: 0x2b803
   __TEXT.__oslogstring: 0x200
   __TEXT.__dlopen_cstrs: 0x4f
   __TEXT.__swift5_typeref: 0x3a0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6249
-  Symbols:   13181
-  CStrings:  10906
+  Functions: 6251
+  Symbols:   13184
+  CStrings:  10911
 
Symbols:
+ GCC_except_table101
+ GCC_except_table104
+ GCC_except_table155
+ ___CSIBitmapIsInsideData
+ ___blockFormatForASTCBlockSize
- GCC_except_table100
- GCC_except_table154
Functions:
~ -[_CSIRenditionBlockData expandCSIBitmapData:fromSlice:makeReadOnly:] : 1568 -> 1572
~ ___csiCopyImageTextureDataWithOptions : 560 -> 572
~ _CUIExpandATECompressedDataIntoBuffer : 1044 -> 960
+ ___blockFormatForASTCBlockSize
~ _CUIATECompressedDataFromBuffer : 1212 -> 1320
~ -[_CUIThemeTextureImageRendition _initWithCSIHeader:version:] : 792 -> 880
+ ___CSIBitmapIsInsideData
~ -[_CUIThemePixelRendition _initWithCSIHeader:version:] : 3020 -> 3088
~ ___csiTextureDataLockData : 68 -> 92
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
