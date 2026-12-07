## ScreenSharing

> `/System/Library/PrivateFrameworks/ScreenSharing.framework/Versions/A/ScreenSharing`

```diff

 764.2.105.2.0
-  __TEXT.__text: 0x122708
+  __TEXT.__text: 0x122978
   __TEXT.__auth_stubs: 0x29d0
   __TEXT.__objc_methlist: 0xe618
-  __TEXT.__cstring: 0x2c2b7
+  __TEXT.__cstring: 0x2c31f
   __TEXT.__const: 0x3400
-  __TEXT.__oslogstring: 0x16a50
+  __TEXT.__oslogstring: 0x16aa7
   __TEXT.__gcc_except_tab: 0xefc
   __TEXT.__ustring: 0x166
-  __TEXT.__unwind_info: 0x2a38
+  __TEXT.__unwind_info: 0x2a30
   __TEXT.__objc_classname: 0xec8
   __TEXT.__objc_methname: 0x25fa7
   __TEXT.__objc_methtype: 0x6044

   __DATA_CONST.__objc_arraydata: 0x3b8
   __AUTH_CONST.__auth_got: 0x14f8
   __AUTH_CONST.__const: 0x15c0
-  __AUTH_CONST.__cfstring: 0x7b60
+  __AUTH_CONST.__cfstring: 0x7b80
   __AUTH_CONST.__objc_const: 0x12948
   __AUTH_CONST.__objc_intobj: 0xf0
   __AUTH_CONST.__objc_arrayobj: 0xc0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 5596
+  Functions: 5598
   Symbols:   11873
-  CStrings:  12118
+  CStrings:  12121
 
Functions:
~ _RFBAuthenticateCore : 12480 -> 13000
~ _RFBParseSupportListWithLength : 12 -> 1060
~ _RFBParseSupportList : 1060 -> 12
+ _RFBAuthenticateCore.cold.4
+ _RFBAuthenticateCore.cold.10
CStrings:
+ "0x%08x"
+ "RFBParseSupportListWithLength"
+ "Server protocol error - closing connection"
+ "Server protocol error - closing connection "
- "RFBParseSupportList"
```
