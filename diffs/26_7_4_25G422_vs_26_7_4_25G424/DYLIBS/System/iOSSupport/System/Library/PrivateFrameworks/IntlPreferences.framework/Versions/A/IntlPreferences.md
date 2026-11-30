## IntlPreferences

> `/System/iOSSupport/System/Library/PrivateFrameworks/IntlPreferences.framework/Versions/A/IntlPreferences`

```diff

-475.4.1.0.0
-  __TEXT.__text: 0x18c40
+475.4.1.500.0
+  __TEXT.__text: 0x1949c
   __TEXT.__auth_stubs: 0xa40
-  __TEXT.__objc_methlist: 0x1064
-  __TEXT.__const: 0x1ba
+  __TEXT.__objc_methlist: 0x10ac
+  __TEXT.__const: 0x1ca
   __TEXT.__cstring: 0x1105
-  __TEXT.__oslogstring: 0xbcb
-  __TEXT.__gcc_except_tab: 0x118
+  __TEXT.__oslogstring: 0xced
+  __TEXT.__gcc_except_tab: 0x12c
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0x5a
-  __TEXT.__unwind_info: 0x500
+  __TEXT.__unwind_info: 0x530
   __TEXT.__objc_classname: 0x2d2
-  __TEXT.__objc_methname: 0x3762
-  __TEXT.__objc_methtype: 0x418
-  __TEXT.__objc_stubs: 0x2fe0
-  __DATA_CONST.__got: 0x298
-  __DATA_CONST.__const: 0x500
+  __TEXT.__objc_methname: 0x38d2
+  __TEXT.__objc_methtype: 0x44b
+  __TEXT.__objc_stubs: 0x3040
+  __DATA_CONST.__got: 0x2a8
+  __DATA_CONST.__const: 0x550
   __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf20
+  __DATA_CONST.__objc_selrefs: 0xf58
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_arraydata: 0x360
   __AUTH_CONST.__auth_got: 0x530
   __AUTH_CONST.__const: 0x260
   __AUTH_CONST.__cfstring: 0x19c0
-  __AUTH_CONST.__objc_const: 0x14f0
+  __AUTH_CONST.__objc_const: 0x1500
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x1b0
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 392
-  Symbols:   1238
-  CStrings:  920
+  Functions: 401
+  Symbols:   1253
+  CStrings:  932
 
Symbols:
+ +[IntlUtility _migratePerAppLanguageSelectionOutOfGlobalDomain]
+ +[IntlUtility _perAppLanguageSelectionBundleIdentifiersFromPrivateDomain]
+ +[IntlUtility _updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:]
+ +[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]
+ GCC_except_table95
+ ___49+[IntlUtility _setPreferredLanguage:forBundleID:]_block_invoke
+ ___55+[IntlUtility perAppLanguageSelectionBundleIdentifiers]_block_invoke
+ ___70+[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]_block_invoke
+ ___NSArray0__struct
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSArray"8lr32l8
+ ___block_descriptor_48_e8_32bs_e17_v16?0"NSError"8ls32l8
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
