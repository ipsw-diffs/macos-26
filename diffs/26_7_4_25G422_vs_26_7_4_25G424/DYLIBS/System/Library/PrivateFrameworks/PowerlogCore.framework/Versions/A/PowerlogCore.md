## PowerlogCore

> `/System/Library/PrivateFrameworks/PowerlogCore.framework/Versions/A/PowerlogCore`

```diff

-3031.160.6.0.0
-  __TEXT.__text: 0xd1c7c
-  __TEXT.__auth_stubs: 0x15b0
+3031.160.6.700.1
+  __TEXT.__text: 0xd2248
+  __TEXT.__auth_stubs: 0x1600
   __TEXT.__objc_methlist: 0x8050
-  __TEXT.__const: 0x658
-  __TEXT.__cstring: 0x39f94
-  __TEXT.__oslogstring: 0x678f
+  __TEXT.__const: 0x668
+  __TEXT.__cstring: 0x39f69
+  __TEXT.__oslogstring: 0x6a3f
   __TEXT.__gcc_except_tab: 0x1fec
-  __TEXT.__unwind_info: 0x2a00
+  __TEXT.__unwind_info: 0x2a10
   __TEXT.__objc_classname: 0x888
-  __TEXT.__objc_methname: 0x11b18
+  __TEXT.__objc_methname: 0x11afa
   __TEXT.__objc_methtype: 0x1848
-  __TEXT.__objc_stubs: 0xe2e0
-  __DATA_CONST.__got: 0x5c8
+  __TEXT.__objc_stubs: 0xe2c0
+  __DATA_CONST.__got: 0x5c0
   __DATA_CONST.__const: 0xe20
   __DATA_CONST.__objc_classlist: 0x320
   __DATA_CONST.__objc_nlclslist: 0x80
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4b70
+  __DATA_CONST.__objc_selrefs: 0x4b68
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x290
   __DATA_CONST.__objc_arraydata: 0x3d7b0
-  __AUTH_CONST.__auth_got: 0xae8
+  __AUTH_CONST.__auth_got: 0xb10
   __AUTH_CONST.__const: 0x35a0
-  __AUTH_CONST.__cfstring: 0x5e840
+  __AUTH_CONST.__cfstring: 0x5e800
   __AUTH_CONST.__objc_const: 0x8be8
   __AUTH_CONST.__objc_intobj: 0x48c0
   __AUTH_CONST.__objc_doubleobj: 0x12d0

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 4250
-  Symbols:   7964
-  CStrings:  16606
+  Functions: 4259
+  Symbols:   7967
+  CStrings:  16613
 
Symbols:
+ _fchown
+ _fstat
+ _geteuid
+ _getpwnam_r
+ _sysconf
- _NSFileOwnerAccountName
- _objc_msgSend$dictionaryWithObjectsAndKeys:
CStrings:
+ "Ignoring requested owner of unexpected class %{public}@"
+ "Not applying requested ownership: fchown failed %{darwin.errno}d"
+ "Not applying requested ownership: fstat failed %{darwin.errno}d"
+ "Not applying requested ownership: open failed %{darwin.errno}d"
+ "Not applying requested ownership: passwd buffer allocation failed"
+ "Not applying requested ownership: unexpected file (mode 0%o links %u uid %u)"
+ "Not applying requested ownership: unknown user (rc %d)"
+ "Refusing submission request: destination path is missing or of unexpected class %{public}@"
+ "Submission file not placed at destination '%{public}@': %{public}@"
+ "Submission file not placed at destination '%{public}@': requested owner not applied"
- "Error moving file %@"
- "Error setting attr %@"
- "dictionaryWithObjectsAndKeys:"
```
