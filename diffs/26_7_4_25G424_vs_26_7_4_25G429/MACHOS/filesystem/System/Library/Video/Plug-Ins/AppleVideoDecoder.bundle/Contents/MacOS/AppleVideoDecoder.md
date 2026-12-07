## AppleVideoDecoder

> `/System/Library/Video/Plug-Ins/AppleVideoDecoder.bundle/Contents/MacOS/AppleVideoDecoder`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

 965.0.0.0.0
-  __TEXT.__text: 0x12348c
+  __TEXT.__text: 0x12394c
   __TEXT.__auth_stubs: 0xe90
   __TEXT.__const: 0xbc9d
-  __TEXT.__oslogstring: 0x14844
-  __TEXT.__cstring: 0x51db
+  __TEXT.__oslogstring: 0x14a70
+  __TEXT.__cstring: 0x521d
   __TEXT.__gcc_except_tab: 0x740
   __TEXT.__unwind_info: 0x1608
   __DATA_CONST.__auth_got: 0x750

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 3281
+  Functions: 3290
   Symbols:   345
-  CStrings:  1924
+  CStrings:  1932
 
CStrings:
+ "17:34:24"
+ "17:34:25"
+ "AppleAVD: ERROR: %{public}s(): %u reference pictures already marked, cannot add another\n\n"
+ "AppleAVD: ERROR: %{public}s(): [pred] rps->NumDeltaPocs >= HEVC_MAX_DPB, is %d\n"
+ "AppleAVD: ERROR: %{public}s(): [pred] rps->NumNegativePics >= HEVC_MAX_DPB, is %d\n"
+ "AppleAVD: ERROR: %{public}s(): [pred] rps->NumPositivePics >= HEVC_MAX_DPB, is %d\n"
+ "AppleAVD: ERROR: %{public}s(): rps->NumNegativePics >= HEVC_MAX_DPB, is %d\n"
+ "AppleAVD: ERROR: %{public}s(): rps->NumPositivePics >= HEVC_MAX_DPB, is %d\n"
+ "AppleAVD: INFO: %{public}s(): tile %u size header past buffer end\n\n"
+ "Nov 20 2026"
+ "reference count exceeds AvcRefPrms bound"
+ "slice->short_term_ref_pic_set_idx"
- "20:59:54"
- "20:59:56"
- "20:59:57"
- "Nov 17 2026"
```
