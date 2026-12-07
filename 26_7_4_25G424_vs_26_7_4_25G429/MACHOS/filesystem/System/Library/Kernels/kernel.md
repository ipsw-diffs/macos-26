## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__mod_init_func`
- `__KLDDATA.__init`
- `__KLDDATA.__init_entry_set`
- `__KLDDATA.__static_ifinit`
- `__CTF.__ctf`

```diff

 12377.161.15.702.20
-  __TEXT.__text: 0x8d1f10
+  __TEXT.__text: 0x8d1f90
   __TEXT.__const: 0x44db0
   __TEXT.__os_log: 0x4807b
   __TEXT.__cstring: 0x9f24b

   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4d6d4
   __CTF.__ctf: 0xddda6
-  Functions: 26476
+  Functions: 26477
   Symbols:   23796
   CStrings:  25582
 
```
