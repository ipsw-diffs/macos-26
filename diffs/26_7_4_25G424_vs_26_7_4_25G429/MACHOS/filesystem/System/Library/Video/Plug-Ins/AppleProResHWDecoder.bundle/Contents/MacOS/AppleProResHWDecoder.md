## AppleProResHWDecoder

> `/System/Library/Video/Plug-Ins/AppleProResHWDecoder.bundle/Contents/MacOS/AppleProResHWDecoder`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

 577.0.0.0.0
-  __TEXT.__text: 0x21310
+  __TEXT.__text: 0x217e8
   __TEXT.__auth_stubs: 0x9f0
   __TEXT.__const: 0x74378
-  __TEXT.__gcc_except_tab: 0x448
-  __TEXT.__cstring: 0x1122
-  __TEXT.__oslogstring: 0x4194
+  __TEXT.__gcc_except_tab: 0x454
+  __TEXT.__cstring: 0x116a
+  __TEXT.__oslogstring: 0x43c7
   __TEXT.__unwind_info: 0x3e8
   __DATA_CONST.__auth_got: 0x500
   __DATA_CONST.__got: 0x1e0

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 501
+  Functions: 507
   Symbols:   226
-  CStrings:  376
+  CStrings:  385
 
CStrings:
+ "ERROR AppleProResHW (0x%x): %d: %s(): AppleProResHW: GetSubFrameInfo failed for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetDecodeChunkInfo failed (%d) for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameInfo failed for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameSliceInfo failed (%d) for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): Slice data for subframe %d picture %d exceeds frameSize %u\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): number of subframes (%d) exceeds maximum limit\n"
+ "ERROR AppleProResHW: %d: %s(): failed to make subframe Id=%d\n"
+ "ProResDecoder_GetSubFrameInfo"
+ "ProResDecoder_GetSubFramePictureSliceInfo"
```
