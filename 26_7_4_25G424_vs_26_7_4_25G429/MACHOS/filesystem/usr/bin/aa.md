## aa

> `/usr/bin/aa`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

 450.160.2.700.1
-  __TEXT.__text: 0x11704
+  __TEXT.__text: 0x11724
   __TEXT.__auth_stubs: 0xd80
-  __TEXT.__cstring: 0x64b1
+  __TEXT.__cstring: 0x64cb
   __TEXT.__const: 0xd8
   __TEXT.__oslogstring: 0x31
   __TEXT.__unwind_info: 0x2a8

   - /usr/lib/libSystem.B.dylib
   Functions: 191
   Symbols:   227
-  CStrings:  645
+  CStrings:  646
 
Functions:
~ sub_100002b54 : 936 -> 968
CStrings:
+ "Error setting quarantine\n"
```
