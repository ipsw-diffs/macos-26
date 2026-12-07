## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation`

```diff

-304.5.4.1.100
-  __TEXT.__text: 0x497ec
-  __TEXT.__auth_stubs: 0xf10
-  __TEXT.__objc_methlist: 0x3360
-  __TEXT.__const: 0x1a6
-  __TEXT.__cstring: 0x4129
-  __TEXT.__oslogstring: 0x3336
-  __TEXT.__gcc_except_tab: 0xe88
-  __TEXT.__unwind_info: 0x13a8
+304.5.4.1.101
+  __TEXT.__text: 0x4b7a0
+  __TEXT.__auth_stubs: 0x1010
+  __TEXT.__objc_methlist: 0x3388
+  __TEXT.__const: 0x226
+  __TEXT.__cstring: 0x44e5
+  __TEXT.__oslogstring: 0x347f
+  __TEXT.__gcc_except_tab: 0xf6c
+  __TEXT.__unwind_info: 0x1408
   __TEXT.__objc_classname: 0x757
-  __TEXT.__objc_methname: 0x77ea
-  __TEXT.__objc_methtype: 0x1324
-  __TEXT.__objc_stubs: 0x5980
-  __DATA_CONST.__got: 0x530
-  __DATA_CONST.__const: 0x670
+  __TEXT.__objc_methname: 0x78de
+  __TEXT.__objc_methtype: 0x13a4
+  __TEXT.__objc_stubs: 0x5a20
+  __DATA_CONST.__got: 0x558
+  __DATA_CONST.__const: 0x680
   __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e68
+  __DATA_CONST.__objc_selrefs: 0x1ea8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x188
-  __DATA_CONST.__objc_arraydata: 0x218
-  __AUTH_CONST.__auth_got: 0x798
-  __AUTH_CONST.__const: 0x18a0
-  __AUTH_CONST.__cfstring: 0x4080
-  __AUTH_CONST.__objc_const: 0x8460
-  __AUTH_CONST.__objc_arrayobj: 0x108
+  __DATA_CONST.__objc_arraydata: 0x230
+  __AUTH_CONST.__auth_got: 0x818
+  __AUTH_CONST.__const: 0x1920
+  __AUTH_CONST.__cfstring: 0x4360
+  __AUTH_CONST.__objc_const: 0x8480
+  __AUTH_CONST.__objc_arrayobj: 0x120
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x2f0
+  __DATA.__objc_ivar: 0x2f4
   __DATA.__data: 0x850
-  __DATA.__bss: 0xb0
+  __DATA.__bss: 0xc0
   __DATA_DIRTY.__objc_data: 0xb90
   __DATA_DIRTY.__bss: 0x1f0
   __DATA_DIRTY.__common: 0xc

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1744
-  Symbols:   3472
-  CStrings:  2373
+  Functions: 1770
+  Symbols:   3523
+  CStrings:  2413
 
Symbols:
+ -[PFPosterArchiveManifest initWithDataRepresentation:error:]
+ -[PFPosterArchiver _setExtractionBudget:]
+ -[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ GCC_except_table86
+ GCC_except_table87
+ GCC_except_table91
+ _AAEntryACLBlobClear
+ _AAEntryXATBlobClear
+ _AAHeaderGetFieldUInt
+ _AAHeaderGetKeyIndex
+ _AAHeaderGetPayloadSize
+ _CFDataCreate
+ _CFSetAddValue
+ _CFSetContainsValue
+ _CFSetCreateMutable
+ _NSURLErrorKey
+ _NSURLFileResourceTypeRegular
+ _NSURLFileSizeKey
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_IVAR_$_PFPosterArchiver._extractionBudget
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestMaximumSize
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ _PFZipArchiveCopyDataToWriteDiskArchive
+ __PFFileURLContainsOnlyFilesAndDirectoriesError
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.disallowedCharacters
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.onceToken
+ __PFPosterArchiverExtractEntryMessageProc
+ __PFPosterArchiverExtractZip
+ __PFPosterArchiverExtractionContextAddDirectoryEntryPath
+ __PFPosterArchiverExtractionContextChargeEntry
+ __PFPosterArchiverExtractionContextError
+ __PFPosterArchiverExtractionContextRejectEntry
+ __PFPosterArchiverExtractionPathKeyCreate
+ __PFPosterArchiverUnsupportedArchiveError
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke_2
+ ___PFPosterArchiverExtractAppleArchiveData_block_invoke
+ ____PFFileURLFirstEntryThatIsNotAFileOrDirectory_block_invoke
+ ____PFPosterArchiveManifestIsValidExtensionIdentifier_block_invoke
+ ___block_descriptor_40_e8_32bs_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_48_e8_32s40r_e27_B24?0"NSURL"8"NSError"16l
+ ___block_descriptor_48_e8_32s40s_e19_B24?0"NSURL"8^16l
+ ___strlcpy_chk
+ _bzero
+ _chmod
+ _fcntl
+ _fts_close
+ _fts_open
+ _fts_read
+ _kCFTypeSetCallBacks
+ _objc_msgSend$_unarchiveWithErrorReportingHandler:manifest:error:
+ _objc_msgSend$characterSetWithCharactersInString:
+ _objc_msgSend$containsString:
+ _objc_msgSend$dictionaryWithObject:forKey:
+ _objc_msgSend$initWithDataRepresentation:error:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$rangeOfCharacterFromSet:
- GCC_except_table72
- _PFAppleArchiveDecompressStream
- __Z15PFUnarchiverZipP5NSURLS0_
- __Z15PFUnarchiverZipP6NSDataP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURLm
- __Z15PFUnarchiverZipiP5NSURL
- __Z15PFUnarchiverZipiP5NSURLm
- ___57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke_2
- ___65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8l
- _objc_msgSend$_unarchiveWithHandler:manifest:error:
- _objc_msgSend$initWithDataRepresentation:
CStrings:
+ "'%c'"
+ ".."
+ "AppleArchive extraction failed: %{public}@"
+ "Archive contains an entry that isn't a file or directory, Unsupported archive: %{public}@"
+ "Archive entries add up to more than the total size limit of %llu bytes"
+ "Archive entries, at one per path component, are over the entry count limit of %llu"
+ "Archive entry of %llu bytes is over the entry size limit of %llu bytes"
+ "Archive entry of type %@ isn't a file or directory"
+ "Archive file entry has no data of its own"
+ "B24@?0@\"NSURL\"8^@16"
+ "Extraction failed (process %zd, close %d)"
+ "Filesystem error"
+ "Manifest %@ is not a number"
+ "Manifest archiveVersion is missing, not a number or unsupported"
+ "Manifest configurationUUID is not a UUID string"
+ "Manifest extensionIdentifier is not a single path component"
+ "Manifest is not a dictionary"
+ "Manifest is too large, Unsupported archive: %{public}@"
+ "Manifest of %llu bytes is over the %llu byte limit"
+ "Manifest role is not a string"
+ "Out of storage"
+ "Unable to open the archive decoding stream"
+ "Unable to open the archive stream"
+ "Unable to open the decompression stream"
+ "Unable to open the extraction stream"
+ "Unable to remove placement URL %@: %{public}@"
+ "Unable to set F_SETNOSIGPIPE on the archive pipe: %{public}@"
+ "ZIP extraction failed"
+ "ZIP extraction failed: %{public}@"
+ "_extractionBudget"
+ "_setExtractionBudget:"
+ "_unarchiveWithErrorReportingHandler:manifest:error:"
+ "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789.-_"
+ "characterSetWithCharactersInString:"
+ "containsString:"
+ "dictionaryWithObject:forKey:"
+ "initWithDataRepresentation:error:"
+ "invertedSet"
+ "rangeOfCharacterFromSet:"
+ "v40@0:8{PFArchiveExtractionBudget=QQQ}16"
+ "{PFArchiveExtractionBudget=\"maximumEntryCount\"Q\"maximumEntrySize\"Q\"maximumTotalSize\"Q}"
- "B16@?0@\"NSURL\"8"
```
