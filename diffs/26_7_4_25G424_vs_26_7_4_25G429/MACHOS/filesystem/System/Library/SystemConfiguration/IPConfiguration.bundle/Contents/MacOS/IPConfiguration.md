## IPConfiguration

> `/System/Library/SystemConfiguration/IPConfiguration.bundle/Contents/MacOS/IPConfiguration`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 534.160.2.701.1
-  __TEXT.__text: 0x5c338
-  __TEXT.__auth_stubs: 0x1140
+  __TEXT.__text: 0x5c59c
+  __TEXT.__auth_stubs: 0x1160
   __TEXT.__const: 0x310
-  __TEXT.__cstring: 0x420c
-  __TEXT.__oslogstring: 0x6145
+  __TEXT.__cstring: 0x420e
+  __TEXT.__oslogstring: 0x61ab
   __TEXT.__unwind_info: 0xbf0
-  __DATA_CONST.__auth_got: 0x8a0
+  __DATA_CONST.__auth_got: 0x8b0
   __DATA_CONST.__got: 0x400
   __DATA_CONST.__auth_ptr: 0xf8
   __DATA_CONST.__const: 0x1e00
-  __DATA_CONST.__cfstring: 0x2c60
+  __DATA_CONST.__cfstring: 0x2c80
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA.__data: 0x118
   __DATA.__bss: 0x210

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1033
-  Symbols:   519
-  CStrings:  1732
+  Functions: 1034
+  Symbols:   521
+  CStrings:  1735
 
Symbols:
+ _CFStringCreateWithSubstring
+ _CFStringFind
CStrings:
+ "%s: ignoring PvD ID '%@' that isn't a valid hostname"
+ "."
+ "Ignoring PvD ID '%@' that isn't a valid hostname"
```
