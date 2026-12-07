## libresolv.9.dylib

> `/usr/lib/libresolv.9.dylib`

```diff

 96.0.0.701.1
-  __TEXT.__text: 0x18850
+  __TEXT.__text: 0x18884
   __TEXT.__auth_stubs: 0x820
   __TEXT.__const: 0x40a
-  __TEXT.__cstring: 0x21c7
+  __TEXT.__cstring: 0x21fd
   __TEXT.__unwind_info: 0x338
   __DATA_CONST.__got: 0x38
   __DATA_CONST.__const: 0xac8

   __DATA_DIRTY.__data: 0x18
   __DATA_DIRTY.__bss: 0x10
   - /usr/lib/libSystem.B.dylib
-  Functions: 244
+  Functions: 245
   Symbols:   422
-  CStrings:  602
+  CStrings:  605
 
Functions:
~ _res_build : 1608 -> 1616
CStrings:
+ "consumed < sizeof(res->defdname)"
+ "res_build"
+ "res_init.c"
```
