## linkd

> `/usr/libexec/linkd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

 300.6.4.0.0
-  __TEXT.__text: 0x15aedc
+  __TEXT.__text: 0x15b300
   __TEXT.__auth_stubs: 0x2fe0
   __TEXT.__objc_stubs: 0x2a40
   __TEXT.__objc_methlist: 0x141c

   __TEXT.__swift5_reflstr: 0x1dc1
   __TEXT.__swift5_fieldmd: 0x20d4
   __TEXT.__swift5_assocty: 0x670
-  __TEXT.__cstring: 0x3c9f
+  __TEXT.__cstring: 0x3ccf
   __TEXT.__swift5_capture: 0x1a54
   __TEXT.__swift5_proto: 0x4a0
   __TEXT.__swift5_types: 0x284

   __TEXT.__objc_methname: 0x493d
   __TEXT.__objc_methtype: 0x1a9b
   __TEXT.__swift5_mpenum: 0x28
-  __TEXT.__oslogstring: 0x3c0f
+  __TEXT.__oslogstring: 0x3c7f
   __TEXT.__swift5_protos: 0xa0
   __TEXT.__swift_as_entry: 0x8dc
   __TEXT.__swift_as_ret: 0x8c0
-  __TEXT.__unwind_info: 0x7080
-  __TEXT.__eh_frame: 0x130cc
+  __TEXT.__unwind_info: 0x7078
+  __TEXT.__eh_frame: 0x13104
   __DATA_CONST.__auth_got: 0x17f8
   __DATA_CONST.__got: 0xc28
   __DATA_CONST.__auth_ptr: 0xe60

   __DATA.__objc_const: 0x2978
   __DATA.__objc_selrefs: 0xf58
   __DATA.__objc_data: 0xbb0
-  __DATA.__data: 0x5aa8
+  __DATA.__data: 0x5ac8
   __DATA.__bss: 0x5bf0
   __DATA.__common: 0xef8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 8583
+  Functions: 8585
   Symbols:   1464
-  CStrings:  1436
+  CStrings:  1438
 
CStrings:
+ "ExtensionEntitlementAudit: %{public}s (pid %{public}d) lacks both %{public}s and %{public}s, REJECTED"
+ "com.apple.private.appintents.connection"
```
