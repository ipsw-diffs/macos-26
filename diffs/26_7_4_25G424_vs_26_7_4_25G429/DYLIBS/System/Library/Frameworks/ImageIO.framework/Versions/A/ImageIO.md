## ImageIO

> `/System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO`

```diff

-2784.102.5.0.0
-  __TEXT.__text: 0x28cdec
+2784.102.6.0.0
+  __TEXT.__text: 0x28cfe0
   __TEXT.__auth_stubs: 0x4ab0
   __TEXT.__objc_methlist: 0xd58
   __TEXT.__const: 0x11b28
-  __TEXT.__gcc_except_tab: 0x1bbfc
-  __TEXT.__cstring: 0x6e216
+  __TEXT.__gcc_except_tab: 0x1bc08
+  __TEXT.__cstring: 0x6e2b0
   __TEXT.__oslogstring: 0x17
   __TEXT.__ustring: 0x30
   __TEXT.__unwind_info: 0xae40

   - /usr/lib/libz.1.dylib
   Functions: 10225
   Symbols:   19903
-  CStrings:  14830
+  CStrings:  14834
 
Functions:
~ __ZN12IIOImageRead23setCachedImageBlockDataEP11imageio_keyPvm : 504 -> 572
~ __ZN16IIOImageAnimator5startEv : 1424 -> 1456
~ ____ZN16IIOImageAnimator5startEv_block_invoke : 1240 -> 1260
~ __ZL26_copyImageBlockSetCallbackPvP15CGImageProvider6CGRect6CGSizePK14__CFDictionary : 644 -> 692
~ __ZN7GPSCopy13readInputFileEPK10__CFString : 296 -> 304
~ __ZN7GPSCopy11processDataEv : 984 -> 1032
~ __ZN13ATXReadPlugin10initializeEP13IIODictionary : 2076 -> 2208
~ __ZN15PSIR_FileWriter20ParseMemoryResourcesEPKvjb : 652 -> 660
~ __Z18ReadCompositeTimesP15CGImageMetadataP19IIOImageReadSessionPK10__CFStringS5_S5_P21CGImageMetadataTagKeyP9tag_entrymb : 792 -> 928
CStrings:
+ "*** ERROR: tag data [%zu + %u] extends past the end of the data [%zu]"
+ "*** bad ATX 'ASTC' data: %llu bytes at %llu, expected %llu bytes\n"
+ "+++ setCachedImageBlockData %s new key: %p:   data: %12p key: %s  (size=%ld) \n"
+ "adding"
+ "replacing with"
- "+++ setCachedImageBlockData adding new key: %p:   data: %12p key: %s  (size=%ld) \n"
```
