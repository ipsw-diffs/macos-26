## mDNSResponder

> `/usr/sbin/mDNSResponder`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 2881.160.4.705.1
-  __TEXT.__text: 0x104244
+  __TEXT.__text: 0x10427c
   __TEXT.__auth_stubs: 0x2f20
   __TEXT.__objc_stubs: 0xe60
   __TEXT.__objc_methlist: 0x2a4
   __TEXT.__const: 0x1220
-  __TEXT.__cstring: 0x189ab
+  __TEXT.__cstring: 0x189fb
   __TEXT.__gcc_except_tab: 0x370
   __TEXT.__oslogstring: 0x1e505
   __TEXT.__objc_classname: 0x5ff

   - /usr/lib/libxml2.2.dylib
   Functions: 1776
   Symbols:   3773
-  CStrings:  4558
+  CStrings:  4560
 
Functions:
~ _putRData : 2456 -> 2524
~ _SetRData : 4508 -> 4504
~ _SanityCheckBitMap : 180 -> 172
CStrings:
+ "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, savelen %d, name %##s"
+ "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, rlen %d, name %##s"
+ "putRData: invalid NSEC length %d"
+ "putRData: invalid NSEC window length %d, avail %d"
- "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
- "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
```
