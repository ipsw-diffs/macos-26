## CoreGraphics

> `/System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics`

```diff

-1965.102.2.0.0
-  __TEXT.__text: 0x50d3b4
+1965.102.4.0.0
+  __TEXT.__text: 0x50d4f0
   __TEXT.__stubs: 0x18
   __TEXT.__auth_stubs: 0x3eb0
   __TEXT.__resolver_help: 0xd8
   __TEXT.__objc_methlist: 0x44f0
   __TEXT.__const: 0x1d03c8
-  __TEXT.__cstring: 0x4593a
+  __TEXT.__cstring: 0x45a38
   __TEXT.__dlopen_cstrs: 0x131
   __TEXT.__constg_swiftt: 0x1408
   __TEXT.__swift5_typeref: 0x161a

   - /usr/lib/swift/libswift_Builtin_float.dylib
   Functions: 13859
   Symbols:   19597
-  CStrings:  13807
+  CStrings:  13813
 
Functions:
~ _convert_indexed : 5692 -> 5604
~ _CGPDFImageCreate : 1476 -> 1484
~ _create_mask : 484 -> 492
~ _create_smask : 812 -> 820
~ _CGPDFImageCreateInline : 1912 -> 1960
~ _get_pixel_ptr : 24 -> 16
~ _CGImageCreateCopyByApplyingSoftMask : 1200 -> 1460
~ _scan : 464 -> 480
~ _CGPDFShadingType6Init : 840 -> 904
CStrings:
+ "%s: vImageConvert_Planar1toPlanar8 failed"
+ "%s: vImagePermuteChannels_ARGB8888 failed"
+ "%s: vImageScale_Planar8 failed"
+ "CG-SEC-185803178: invalid function for type 6/7 shading (range dimension does not match color space)."
+ "Invalid image size"
+ "Invalid mask size"
```
