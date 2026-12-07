## CoreMediaIO

> `/System/Library/Frameworks/CoreMediaIO.framework/Versions/A/CoreMediaIO`

```diff

 5617.100.6.0.13
-  __TEXT.__text: 0xc884c
-  __TEXT.__auth_stubs: 0x1b50
+  __TEXT.__text: 0xc8898
+  __TEXT.__auth_stubs: 0x1b60
   __TEXT.__objc_methlist: 0x224c
   __TEXT.__const: 0x93f
-  __TEXT.__cstring: 0x10362
+  __TEXT.__cstring: 0x103b6
   __TEXT.__oslogstring: 0xfb54
   __TEXT.__gcc_except_tab: 0x7570
   __TEXT.__dlopen_cstrs: 0x10e

   __DATA_CONST.__objc_selrefs: 0x10e8
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x1c8
-  __AUTH_CONST.__auth_got: 0xdc0
+  __AUTH_CONST.__auth_got: 0xdc8
   __AUTH_CONST.__const: 0x2620
-  __AUTH_CONST.__cfstring: 0x4a80
+  __AUTH_CONST.__cfstring: 0x4aa0
   __AUTH_CONST.__objc_const: 0x40d0
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x78

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 3696
-  Symbols:   4319
-  CStrings:  3580
+  Symbols:   4320
+  CStrings:  3582
 
Symbols:
+ _os_variant_has_internal_content
Functions:
~ _cmio_clientIsRunningInXCTestWithSecTask : 76 -> 152
~ ___cmio_getCurrentProcessAuditToken_block_invoke -> _cmio_captureClientHasEntitlementWithSecTask : 68 -> 384
~ _cmio_captureClientHasEntitlementWithSecTask -> ___cmio_getCurrentProcessAuditToken_block_invoke : 384 -> 68
CStrings:
+ "com.apple.coremedia"
+ "com.apple.private.avfoundation.capture.nonstandard-client.allow"
```
