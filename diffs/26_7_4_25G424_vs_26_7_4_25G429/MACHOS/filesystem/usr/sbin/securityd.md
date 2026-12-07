## securityd

> `/usr/sbin/securityd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__dof_security_`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-61901.160.44.705.1
-  __TEXT.__text: 0x70468
-  __TEXT.__auth_stubs: 0x1a50
-  __TEXT.__objc_stubs: 0x3a0
+61901.160.44.705.2
+  __TEXT.__text: 0x70c44
+  __TEXT.__auth_stubs: 0x1a60
+  __TEXT.__objc_stubs: 0x3c0
   __TEXT.__init_offsets: 0x18
   __TEXT.__objc_methlist: 0x50
   __TEXT.__const: 0x24fd
-  __TEXT.__gcc_except_tab: 0x86c4
-  __TEXT.__cstring: 0x1cbd
-  __TEXT.__oslogstring: 0x4b65
+  __TEXT.__gcc_except_tab: 0x8754
+  __TEXT.__cstring: 0x1d32
+  __TEXT.__oslogstring: 0x4cd6
   __TEXT.__objc_classname: 0x29
-  __TEXT.__objc_methname: 0x286
+  __TEXT.__objc_methname: 0x298
   __TEXT.__objc_methtype: 0x7e
   __TEXT.__dof_security_: 0x466
-  __TEXT.__unwind_info: 0x2610
-  __DATA_CONST.__auth_got: 0xd40
+  __TEXT.__unwind_info: 0x2638
+  __DATA_CONST.__auth_got: 0xd48
   __DATA_CONST.__got: 0x240
   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__const: 0x75b8
-  __DATA_CONST.__cfstring: 0x840
+  __DATA_CONST.__cfstring: 0x880
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x20
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA.__objc_const: 0xa0
-  __DATA.__objc_selrefs: 0xf0
+  __DATA.__objc_selrefs: 0xf8
   __DATA.__objc_data: 0x50
   __DATA.__data: 0xb8
   __DATA.__crash_info: 0x148

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libxar.1.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1775
-  Symbols:   505
-  CStrings:  879
+  Functions: 1779
+  Symbols:   506
+  CStrings:  891
 
Symbols:
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateWithAuditToken
- _CFDictionaryGetValueIfPresent
CStrings:
+ "EntitlementRejection-%s"
+ "Extraction requested for %s"
+ "Logging keychain entitlement event failed: couldn't turn entitlment c_str into NSString"
+ "Rejecting client(%s) due to lack of entitlement: '%@'"
+ "checking entitlements of %s"
+ "com.apple.private.securityd.keychain-master-key-extraction"
+ "extractMasterKey"
+ "seccoreanalytics"
+ "securityd: error getting entitlement value: client(%s): %@"
+ "securityd: no SecTask for client(%s); denying %@"
+ "sending entitlement rejection event for LegacyAPICounts: %@ %@"
+ "stringWithFormat:"
```
