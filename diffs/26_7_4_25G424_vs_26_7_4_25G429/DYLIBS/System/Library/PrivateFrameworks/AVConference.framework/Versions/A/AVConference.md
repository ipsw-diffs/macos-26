## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

 2215.5.105.3.0
-  __TEXT.__text: 0x7331f8
+  __TEXT.__text: 0x733970
   __TEXT.__auth_stubs: 0x54a0
-  __TEXT.__objc_methlist: 0x35310
+  __TEXT.__objc_methlist: 0x35338
   __TEXT.__const: 0x17e00
-  __TEXT.__cstring: 0x8ce30
-  __TEXT.__oslogstring: 0x118dce
-  __TEXT.__gcc_except_tab: 0x2ed8
+  __TEXT.__cstring: 0x8ce92
+  __TEXT.__oslogstring: 0x118e96
+  __TEXT.__gcc_except_tab: 0x2efc
   __TEXT.__ustring: 0x2d4
-  __TEXT.__unwind_info: 0x10a78
+  __TEXT.__unwind_info: 0x10a98
   __TEXT.__objc_classname: 0x4ebf
-  __TEXT.__objc_methname: 0x7c947
-  __TEXT.__objc_methtype: 0x28023
-  __TEXT.__objc_stubs: 0x4d600
+  __TEXT.__objc_methname: 0x7ca11
+  __TEXT.__objc_methtype: 0x28049
+  __TEXT.__objc_stubs: 0x4d680
   __DATA_CONST.__got: 0x1650
   __DATA_CONST.__const: 0x3670
   __DATA_CONST.__objc_classlist: 0x12e0
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x490
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x163f8
+  __DATA_CONST.__objc_selrefs: 0x16418
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x10c8
   __DATA_CONST.__objc_arraydata: 0x25d8
   __AUTH_CONST.__auth_got: 0x2a68
-  __AUTH_CONST.__const: 0x7c68
+  __AUTH_CONST.__const: 0x7c98
   __AUTH_CONST.__cfstring: 0x25e20
-  __AUTH_CONST.__objc_const: 0x63480
+  __AUTH_CONST.__objc_const: 0x634a0
   __AUTH_CONST.__objc_intobj: 0x44a0
   __AUTH_CONST.__objc_arrayobj: 0x1b00
   __AUTH_CONST.__objc_floatobj: 0x30

   __AUTH_CONST.__objc_dictobj: 0x2d0
   __AUTH.__objc_data: 0xeb0
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x6cb0
+  __DATA.__objc_ivar: 0x6cb4
   __DATA.__data: 0x7940
   __DATA.__bss: 0x958
   __DATA.__common: 0x9

   - /usr/lib/libspindump.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 32167
-  Symbols:   48241
-  CStrings:  51175
+  Functions: 32174
+  Symbols:   48255
+  CStrings:  51186
 
Symbols:
+ -[VCMediaStreamManager isStreamToken:ownedByClientPID:]
+ -[VCMediaStreamManager pidForStreamToken:]
+ -[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]
+ -[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]
+ GCC_except_table111
+ GCC_except_table126
+ GCC_except_table151
+ GCC_except_table184
+ GCC_except_table186
+ GCC_except_table200
+ GCC_except_table223
+ GCC_except_table260
+ GCC_except_table68
+ _OBJC_IVAR_$_VCMediaStreamManager._streamTokenClientPIDDictionary
+ ___55-[VCMediaStreamManager isStreamToken:ownedByClientPID:]_block_invoke
+ ___68-[VCVideoCaptureServer sendMessageToCameraPreviewClients:arguments:]_block_invoke
+ ___block_descriptor_40_e8_32o_e39_B64?0"NSDictionary"8{?=[8I]}16q48^56l
+ _objc_msgSend$isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:
+ _objc_msgSend$isStreamToken:ownedByClientPID:
+ _objc_msgSend$pidForStreamToken:
+ _objc_msgSend$sendMessageToCameraPreviewClients:arguments:
- GCC_except_table107
- GCC_except_table147
- GCC_except_table178
- GCC_except_table180
- GCC_except_table196
- GCC_except_table221
- GCC_except_table258
CStrings:
+ " [%s] %s:%d %@(%p) Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d Public client does not own stream. streamToken=%ld clientPID=%d"
+ " [%s] %s:%d streamToken=%@, clientPID=%d"
+ "-[VCRemoteVideoManager isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:]"
+ "B28@0:8q16i24"
+ "B64@0:8@16{?=[8I]}24q56"
+ "_streamTokenClientPIDDictionary"
+ "isClientAuthorizedToInitializeWithArguments:auditToken:entitlementStatus:"
+ "isStreamToken:ownedByClientPID:"
+ "pidForStreamToken:"
+ "sendMessageToCameraPreviewClients:arguments:"
```
