## rsync

> `/usr/bin/rsync`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 184.0.0.701.1
-  __TEXT.__text: 0x48480
+  __TEXT.__text: 0x48a9c
   __TEXT.__auth_stubs: 0xcc0
   __TEXT.__const: 0x57a8
-  __TEXT.__cstring: 0x7ba8
-  __TEXT.__oslogstring: 0x2f63
+  __TEXT.__cstring: 0x7c20
+  __TEXT.__oslogstring: 0x2fdb
   __TEXT.__unwind_info: 0x618
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__auth_got: 0x660

   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libsbuf.dylib
   - /usr/lib/libutil.dylib
-  Functions: 1206
+  Functions: 1212
   Symbols:   228
-  CStrings:  1531
+  CStrings:  1535
 
CStrings:
+ "%s: parent %s is missing or not a directory"
+ "%s: parent %s is not a directory"
+ "%s: path too long"
+ "flist_recv_check_parents"
```
