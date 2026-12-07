## com.apple.filesystems.smbfs

> `com.apple.filesystems.smbfs`

```diff

 538.161.2.702.5
   __TEXT.__const: 0xc25
   __TEXT.__cstring: 0x490e
-  __TEXT.__os_log: 0x164c1
-  __TEXT_EXEC.__text: 0x7d1c0
+  __TEXT.__os_log: 0x1650f
+  __TEXT_EXEC.__text: 0x7d20c
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xdf8
   __DATA.__bss: 0x106c

   __DATA_CONST.__kalloc_var: 0x460
   Functions: 767
   Symbols:   2093
-  CStrings:  2533
+  CStrings:  2534
 
Functions:
~ _smb3_msg_decrypt : 1848 -> 1844
~ _smb2_smb_parse_ioctl : 1112 -> 1192
CStrings:
+ "%s: FSCTL_DFS_GET_REFERRALS/PIPE data too long: ret_output_len=%u avail=%lld\n"
```
