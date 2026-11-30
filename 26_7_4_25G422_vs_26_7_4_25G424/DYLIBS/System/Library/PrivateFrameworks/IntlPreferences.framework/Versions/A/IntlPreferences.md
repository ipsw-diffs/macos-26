## IntlPreferences

> `/System/Library/PrivateFrameworks/IntlPreferences.framework/Versions/A/IntlPreferences`

```diff

-475.4.1.0.0
-  __TEXT.__text: 0x2caa4
+475.4.1.500.0
+  __TEXT.__text: 0x2d360
   __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x2644
+  __TEXT.__objc_methlist: 0x268c
   __TEXT.__const: 0x202
   __TEXT.__cstring: 0x29e5
   __TEXT.__ustring: 0x58
-  __TEXT.__gcc_except_tab: 0x330
+  __TEXT.__gcc_except_tab: 0x344
   __TEXT.__dlopen_cstrs: 0xea
-  __TEXT.__oslogstring: 0x10fd
+  __TEXT.__oslogstring: 0x121f
   __TEXT.__swift5_typeref: 0x4a
-  __TEXT.__unwind_info: 0x990
+  __TEXT.__unwind_info: 0x9b8
   __TEXT.__objc_classname: 0x472
-  __TEXT.__objc_methname: 0x887b
-  __TEXT.__objc_methtype: 0x18c0
-  __TEXT.__objc_stubs: 0x6560
-  __DATA_CONST.__got: 0x4f8
+  __TEXT.__objc_methname: 0x89eb
+  __TEXT.__objc_methtype: 0x18f3
+  __TEXT.__objc_stubs: 0x65c0
+  __DATA_CONST.__got: 0x500
   __DATA_CONST.__const: 0x2b0
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2208
+  __DATA_CONST.__objc_selrefs: 0x2240
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0x890
   __AUTH_CONST.__auth_got: 0x5e0
-  __AUTH_CONST.__const: 0x9d0
+  __AUTH_CONST.__const: 0xa30
   __AUTH_CONST.__cfstring: 0x3a40
-  __AUTH_CONST.__objc_const: 0x4708
+  __AUTH_CONST.__objc_const: 0x4718
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_dictobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0x1c8

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 811
-  Symbols:   2417
-  CStrings:  2181
+  Functions: 820
+  Symbols:   2431
+  CStrings:  2193
 
Symbols:
+ +[IntlUtility _migratePerAppLanguageSelectionOutOfGlobalDomain]
+ +[IntlUtility _perAppLanguageSelectionBundleIdentifiersFromPrivateDomain]
+ +[IntlUtility _updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:]
+ +[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]
+ GCC_except_table105
+ ___49+[IntlUtility _setPreferredLanguage:forBundleID:]_block_invoke
+ ___55+[IntlUtility perAppLanguageSelectionBundleIdentifiers]_block_invoke
+ ___70+[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSArray"8l
+ ___block_descriptor_48_e8_32bs_e17_v16?0"NSError"8l
+ _kCFPreferencesCurrentApplication
+ _objc_msgSend$_perAppLanguageSelectionBundleIdentifiersFromPrivateDomain
+ _objc_msgSend$perAppLanguageSelectionBundleIdentifiersWithReply:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$updatePerAppLanguageSelectionForBundleID:selected:
- _objc_msgSend$perAppLanguageSelectionBundleIdentifiers
CStrings:
+ "[%{public}@]: Error obtaining remote object proxy to update per-app-language selection, %{public}@"
+ "[%{public}@]: Migrated per-app-language index (%lu entries) from global domain into private domain"
+ "[%{public}@]: Private per-app-language index already present; discarding legacy global copy"
+ "_migratePerAppLanguageSelectionOutOfGlobalDomain"
+ "_perAppLanguageSelectionBundleIdentifiersFromPrivateDomain"
+ "_updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:"
+ "perAppLanguageSelectionBundleIdentifiersWithCompletion:"
+ "perAppLanguageSelectionBundleIdentifiersWithReply:"
+ "remoteObjectProxyWithErrorHandler:"
+ "updatePerAppLanguageSelectionForBundleID:selected:"
+ "v24@0:8@?<v@?@\"NSArray\">16"
+ "v28@0:8@\"NSString\"16B24"
```
