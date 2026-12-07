## sharingd

> `/usr/libexec/sharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2094.70.81.1.4
-  __TEXT.__text: 0x69d938
-  __TEXT.__auth_stubs: 0x9340
+  __TEXT.__text: 0x69dee4
+  __TEXT.__auth_stubs: 0x9330
   __TEXT.__objc_stubs: 0x29f60
   __TEXT.__objc_methlist: 0x1aa84
   __TEXT.__cstring: 0x32396

   __TEXT.__objc_classname: 0x52d1
   __TEXT.__objc_methtype: 0x93d9
   __TEXT.__const: 0x1bc99
-  __TEXT.__oslogstring: 0x32d21
+  __TEXT.__oslogstring: 0x32df1
   __TEXT.__gcc_except_tab: 0x2ed0
   __TEXT.__ustring: 0x50
   __TEXT.__dlopen_cstrs: 0x1c0

   __TEXT.__swift5_capture: 0x45d4
   __TEXT.__swift5_protos: 0x224
   __TEXT.__swift5_mpenum: 0x1c
-  __TEXT.__unwind_info: 0x139a8
-  __TEXT.__eh_frame: 0x249b0
-  __DATA_CONST.__auth_got: 0x49b0
+  __TEXT.__unwind_info: 0x139b0
+  __TEXT.__eh_frame: 0x249e0
+  __DATA_CONST.__auth_got: 0x49a8
   __DATA_CONST.__got: 0x2cf8
   __DATA_CONST.__auth_ptr: 0x1908
   __DATA_CONST.__const: 0x1c0d0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 24826
-  Symbols:   4080
-  CStrings:  22640
+  Functions: 24827
+  Symbols:   4079
+  CStrings:  22643
 
Symbols:
- _$s10Foundation4DataV15withUnsafeBytesyxxSPyq_GKXEKr0_lF
CStrings:
+ "Rejecting AirDrop stream header with negative declared length %ld"
+ "Rejecting truncated AirDrop stream header (%ld bytes)"
+ "SDAirDropCompressor: rejecting bogus chunk size %ld"
```
