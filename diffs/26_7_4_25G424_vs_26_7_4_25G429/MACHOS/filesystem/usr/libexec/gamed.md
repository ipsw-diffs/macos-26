## gamed

> `/usr/libexec/gamed`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 820.6.10.1.3
-  __TEXT.__text: 0x395bd8
+  __TEXT.__text: 0x395cb0
   __TEXT.__auth_stubs: 0x4850
-  __TEXT.__objc_stubs: 0x1bb20
+  __TEXT.__objc_stubs: 0x1bb40
   __TEXT.__objc_methlist: 0xe22c
   __TEXT.__const: 0x6fd30
   __TEXT.__objc_classname: 0x2b67
-  __TEXT.__oslogstring: 0x186d9
+  __TEXT.__oslogstring: 0x18739
   __TEXT.__cstring: 0x19f01
   __TEXT.__objc_methname: 0x23e57
   __TEXT.__objc_methtype: 0x736d

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 13331
+  Functions: 13332
   Symbols:   2580
-  CStrings:  10594
+  CStrings:  10595
 
CStrings:
+ "shouldAcceptNewConnection: rejecting untrusted signer claiming reserved bundleID=%@ (pid:%d)"
```
