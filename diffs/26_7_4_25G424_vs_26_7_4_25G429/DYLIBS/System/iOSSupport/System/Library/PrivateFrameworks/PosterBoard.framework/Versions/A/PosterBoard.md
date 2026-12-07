## PosterBoard

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterBoard.framework/Versions/A/PosterBoard`

```diff

-304.5.4.1.100
-  __TEXT.__text: 0x17dd68
-  __TEXT.__auth_stubs: 0x34c0
-  __TEXT.__objc_methlist: 0xacf0
+304.5.4.1.101
+  __TEXT.__text: 0x17dfb4
+  __TEXT.__auth_stubs: 0x3520
+  __TEXT.__objc_methlist: 0xacf8
   __TEXT.__const: 0x3cb4
   __TEXT.__gcc_except_tab: 0x3fa8
-  __TEXT.__cstring: 0xf3ba
-  __TEXT.__oslogstring: 0x12752
+  __TEXT.__cstring: 0xf39a
+  __TEXT.__oslogstring: 0x12792
   __TEXT.__dlopen_cstrs: 0x150
   __TEXT.__ustring: 0xe
   __TEXT.__swift5_typeref: 0x4574

   __TEXT.__unwind_info: 0x4b08
   __TEXT.__eh_frame: 0x808
   __TEXT.__objc_classname: 0x286b
-  __TEXT.__objc_methname: 0x26b3a
+  __TEXT.__objc_methname: 0x26b0a
   __TEXT.__objc_methtype: 0x749e
-  __TEXT.__objc_stubs: 0x17d20
+  __TEXT.__objc_stubs: 0x17ca0
   __DATA_CONST.__got: 0x1670
   __DATA_CONST.__const: 0x42f0
   __DATA_CONST.__objc_classlist: 0x570
   __DATA_CONST.__objc_catlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x470
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x71b8
+  __DATA_CONST.__objc_selrefs: 0x71a0
   __DATA_CONST.__objc_protorefs: 0x1b8
   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0x180
-  __AUTH_CONST.__auth_got: 0x1a70
+  __AUTH_CONST.__auth_got: 0x1aa0
   __AUTH_CONST.__const: 0x43e0
-  __AUTH_CONST.__cfstring: 0x9be0
+  __AUTH_CONST.__cfstring: 0x9bc0
   __AUTH_CONST.__objc_const: 0x282e8
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x140

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6752
-  Symbols:   11474
-  CStrings:  8582
+  Functions: 6753
+  Symbols:   11476
+  CStrings:  8580
 
Symbols:
+ +[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ -[PBFPosterConfigurationStoreArchiveManifest initWithDataRepresentation:error:]
+ _PBFUnsupportedArchiveError
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ ___90+[PBFPosterConfigurationStoreArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___block_descriptor_40_e8_32s_e19_B24?0"NSURL"8^16ls32l8
+ _objc_msgSend$_unarchiveWithErrorReportingHandler:manifest:error:
+ _objc_msgSend$initWithDataRepresentation:error:
+ _objc_msgSend$pf_description
- +[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]
- _AAFileStreamOpenWithFD
- _OBJC_CLASS_$_NSPipe
- _PBFAppleArchiveDecompressStream
- ___76+[PBFPosterConfigurationStoreArchiver _unarchiveWithHandler:manifest:error:]_block_invoke
- ___93+[PBFPosterConfigurationStoreArchiver unarchiveConfigurationStoreArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8ls32l8
- _objc_msgSend$_unarchiveWithHandler:manifest:error:
- _objc_msgSend$closeFile
- _objc_msgSend$fileHandleForReading
- _objc_msgSend$fileHandleForWriting
- _objc_msgSend$initWithDataRepresentation:
- _objc_msgSend$pipe
- _objc_msgSend$writeData:error:
CStrings:
+ "B24@?0@\"NSURL\"8^@16"
+ "Unable to remove extraction directory %@: %{public}@"
+ "_unarchiveWithErrorReportingHandler:manifest:error:"
+ "initWithDataRepresentation:error:"
+ "pf_description"
- "_unarchiveWithHandler:manifest:error:"
- "closeFile"
- "com.apple.PosterBoard.UnarchiveConfigurationStore"
- "fileHandleForReading"
- "fileHandleForWriting"
- "pipe"
- "writeData:error:"
```
