## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_classname`

```diff

 2418.6.3.9.405
-  __TEXT.__text: 0xc1c58
-  __TEXT.__auth_stubs: 0x1e20
-  __TEXT.__objc_methlist: 0x46a4
-  __TEXT.__const: 0x3b8
-  __TEXT.__cstring: 0x8c2a
+  __TEXT.__text: 0xc22a8
+  __TEXT.__auth_stubs: 0x1e40
+  __TEXT.__objc_methlist: 0x46cc
+  __TEXT.__const: 0x3c8
+  __TEXT.__cstring: 0x8c37
   __TEXT.__gcc_except_tab: 0x4364
-  __TEXT.__oslogstring: 0xa72c
+  __TEXT.__oslogstring: 0xa7e7
   __TEXT.__unwind_info: 0x2700
   __TEXT.__objc_classname: 0x5af
-  __TEXT.__objc_methname: 0xf99f
+  __TEXT.__objc_methname: 0xfa52
   __TEXT.__objc_methtype: 0x27a8
-  __TEXT.__objc_stubs: 0xc440
+  __TEXT.__objc_stubs: 0xc4a0
   __DATA_CONST.__got: 0xb40
-  __DATA_CONST.__const: 0x5c0
+  __DATA_CONST.__const: 0x5e0
   __DATA_CONST.__objc_classlist: 0x1a0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x38b0
+  __DATA_CONST.__objc_selrefs: 0x38c8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x128
   __DATA_CONST.__objc_arraydata: 0x2c0
-  __AUTH_CONST.__auth_got: 0xf28
+  __AUTH_CONST.__auth_got: 0xf38
   __AUTH_CONST.__const: 0x50f8
-  __AUTH_CONST.__cfstring: 0x7800
-  __AUTH_CONST.__objc_const: 0x59f8
+  __AUTH_CONST.__cfstring: 0x77c0
+  __AUTH_CONST.__objc_const: 0x5a48
   __AUTH_CONST.__objc_arrayobj: 0x318
   __AUTH_CONST.__objc_intobj: 0x1f8
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x4a0
+  __DATA.__objc_ivar: 0x4a8
   __DATA.__data: 0x7f0
   __DATA.__bss: 0x158
   __DATA.__common: 0x4

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  Functions: 3151
-  Symbols:   6207
-  CStrings:  5012
+  Functions: 3156
+  Symbols:   6217
+  CStrings:  5027
 
Symbols:
+ -[SDConnectionConfiguration mayUseSupplementalQueryFields]
+ -[SDConnectionConfiguration platformBinary]
+ -[SDConnectionConfiguration shouldLogSupplementalQueryFieldRejection]
+ -[SPCoreSpotlightTask _makeAdditionalQueryGroupsForQueryContext:]
+ -[SPCoreSpotlightTask _makeInstantAnswersQueryGroupsForQueryContext:]
+ GCC_except_table102
+ GCC_except_table51
+ GCC_except_table54
+ GCC_except_table56
+ GCC_except_table61
+ GCC_except_table64
+ GCC_except_table67
+ GCC_except_table75
+ _OBJC_IVAR_$_SDConnectionConfiguration._platformBinary
+ _OBJC_IVAR_$_SDConnectionConfiguration._supplementalQueryFieldRejectionLogged
+ _SecTaskGetCodeSignStatus
+ _bundleIDsOutsideScope
+ _csops_audittoken
+ _objc_msgSend$_makeAdditionalQueryGroupsForQueryContext:
+ _objc_msgSend$_makeInstantAnswersQueryGroupsForQueryContext:
+ _objc_msgSend$initWithXPCDictionary:decodeOptions:
+ _objc_msgSend$mayUseSupplementalQueryFields
+ _objc_msgSend$platformBinary
+ _objc_msgSend$shouldLogSupplementalQueryFieldRejection
- -[SPCoreSpotlightTask _makeAdditionalQueryStringForQueryContext:]
- -[SPCoreSpotlightTask _makeInstantAnswersQueryStringForQueryContext:]
- GCC_except_table100
- GCC_except_table50
- GCC_except_table53
- GCC_except_table55
- GCC_except_table60
- GCC_except_table63
- GCC_except_table65
- GCC_except_table73
- GCC_except_table81
- _objc_msgSend$_makeAdditionalQueryStringForQueryContext:
- _objc_msgSend$_makeInstantAnswersQueryStringForQueryContext:
- _objc_msgSend$initWithXPCDictionary:
CStrings:
+ "Client %@ sent a query without a context dictionary"
+ "Ignoring search allowed-bundleIDs/allow-mail entitlements from %s client %@ (pid %d)"
+ "Ignoring supplemental query fields from client %@"
+ "TB,R,N,V_platformBinary"
+ "_makeAdditionalQueryGroupsForQueryContext:"
+ "_makeInstantAnswersQueryGroupsForQueryContext:"
+ "_platformBinary"
+ "_supplementalQueryFieldRejectionLogged"
+ "abi"
+ "ad-hoc"
+ "aq"
+ "developer-id"
+ "development"
+ "iab"
+ "iaq"
+ "initWithXPCDictionary:decodeOptions:"
+ "mayUseSupplementalQueryFields"
+ "platformBinary"
+ "self-signed"
+ "shouldLogSupplementalQueryFieldRejection"
- "((%@) && (%@ == \"%@\") && (%@))"
- "((%@) && (%@))"
- "_makeAdditionalQueryStringForQueryContext:"
- "_makeInstantAnswersQueryStringForQueryContext:"
- "initWithXPCDictionary:"
```
