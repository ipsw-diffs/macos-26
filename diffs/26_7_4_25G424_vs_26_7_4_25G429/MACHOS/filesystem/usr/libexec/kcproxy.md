## kcproxy

> `/usr/libexec/kcproxy`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 55335.120.2.701.1
-  __TEXT.__text: 0x2748
-  __TEXT.__auth_stubs: 0x570
+  __TEXT.__text: 0x2778
+  __TEXT.__auth_stubs: 0x580
   __TEXT.__objc_stubs: 0x600
   __TEXT.__objc_methlist: 0x38c
   __TEXT.__const: 0x78

   __TEXT.__objc_classname: 0x43
   __TEXT.__objc_methtype: 0x59e
   __TEXT.__unwind_info: 0xe0
-  __DATA_CONST.__auth_got: 0x2c0
+  __DATA_CONST.__auth_got: 0x2c8
   __DATA_CONST.__got: 0xc8
   __DATA_CONST.__const: 0x30
   __DATA_CONST.__cfstring: 0x2c0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 45
-  Symbols:   119
+  Symbols:   120
   CStrings:  183
 
Symbols:
+ _AuthorizationFree
Functions:
~ sub_10000108c : 156 -> 172
~ sub_100001194 -> sub_1000011a4 : 152 -> 160
~ sub_1000013d4 -> sub_1000013ec : 280 -> 304
```
