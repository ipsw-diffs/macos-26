## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8142.RELEASE.im4p/exclave_sharedcache`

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
-  __TEXT.__text: 0xcab70c
+  __TEXT.__text: 0xcacc48
   __TEXT.__lcxx_override: 0x34c
-  __TEXT.__cstring: 0x92351
+  __TEXT.__cstring: 0x92391
   __TEXT.__const: 0x176094
   __TEXT.__swift5_typeref: 0x25040
   __TEXT.__swift5_reflstr: 0x35518

   __PDATA.__common: 0x2520
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
-  Functions: 48037
+  Functions: 48035
   Symbols:   1
-  CStrings:  13584
+  CStrings:  13585
 
CStrings:
+ "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 17 21:24:16 PST 2026; root:/ExclaveImage4/RELEASE_ARM64E"
+ "Build Date: Tue Nov 17 21:11:38 PST 2026"
+ "ExclaveOS Image4 Framework Version 7.0.0: Tue Nov 17 21:24:16 PST 2026; root:/ExclaveImage4/RELEASE_ARM64E"
+ "Tightbeam array count overflows the array allocation size"
+ "Tue Nov 17 21:58:06 PST 2026"
- "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Sun Nov  8 22:08:21 PST 2026; root:/ExclaveImage4/RELEASE_ARM64E"
- "Build Date: Sun Nov  8 21:53:09 PST 2026"
- "ExclaveOS Image4 Framework Version 7.0.0: Sun Nov  8 22:08:21 PST 2026; root:/ExclaveImage4/RELEASE_ARM64E"
- "Sun Nov  8 22:44:31 PST 2026"
```
