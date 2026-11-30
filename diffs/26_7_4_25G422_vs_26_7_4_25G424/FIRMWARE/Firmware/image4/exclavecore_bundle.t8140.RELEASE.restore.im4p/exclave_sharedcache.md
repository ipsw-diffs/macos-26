## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8140.RELEASE.restore.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__TEXT.__eh_frame`
- `__DATA.__TIGHTBEAM_VT`
- `__DATA.__TIGHTBEAM`
- `__DATA.__data`
- `__DATA.__const`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__data`
- `__PDATA.__const`
- `__PDATA.__shared_cache`
- `__PDATA.__auth_ptr`

```diff

 1148.120.6.0.0
-  __TEXT.__text: 0x5d3ca4
+  __TEXT.__text: 0x5d42d0
   __TEXT.__lcxx_override: 0x34c
-  __TEXT.__cstring: 0x49b01
+  __TEXT.__cstring: 0x49b41
   __TEXT.__const: 0x112894
   __TEXT.__swift5_typeref: 0x11c36
   __TEXT.__swift5_reflstr: 0xf468

   __PDATA.__common: 0x2520
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
-  Functions: 23413
+  Functions: 23411
   Symbols:   1
-  CStrings:  6785
+  CStrings:  6786
 
CStrings:
+ "Tightbeam array count overflows the array allocation size"
```
