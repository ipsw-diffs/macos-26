## replayd

> `/usr/libexec/replayd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 720.3.105.2.0
-  __TEXT.__text: 0xbd718
+  __TEXT.__text: 0xbd7d4
   __TEXT.__auth_stubs: 0x1a60
-  __TEXT.__objc_stubs: 0xd640
+  __TEXT.__objc_stubs: 0xd660
   __TEXT.__objc_methlist: 0x66dc
   __TEXT.__const: 0x3b8
   __TEXT.__oslogstring: 0x11aa6
Functions:
~ sub_100023334 : 804 -> 936
~ sub_1000879b8 -> sub_100087a3c : 844 -> 900
```
