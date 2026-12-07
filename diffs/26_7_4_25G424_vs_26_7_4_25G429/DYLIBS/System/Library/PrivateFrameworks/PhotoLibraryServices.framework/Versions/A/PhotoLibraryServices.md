## PhotoLibraryServices

> `/System/Library/PrivateFrameworks/PhotoLibraryServices.framework/Versions/A/PhotoLibraryServices`

```diff

-860.0.185.0.0
-  __TEXT.__text: 0x762ac0
+860.0.187.0.0
+  __TEXT.__text: 0x762cc4
   __TEXT.__auth_stubs: 0x48f0
   __TEXT.__objc_methlist: 0x40eac
   __TEXT.__const: 0x6a90
   __TEXT.__dlopen_cstrs: 0x671
-  __TEXT.__cstring: 0x62ecb
+  __TEXT.__cstring: 0x62eff
   __TEXT.__swift5_typeref: 0xa66
   __TEXT.__swift5_capture: 0x7d8
   __TEXT.__constg_swiftt: 0x254
   __TEXT.__swift5_reflstr: 0x1a6
   __TEXT.__swift5_fieldmd: 0x20c
-  __TEXT.__oslogstring: 0x7622c
+  __TEXT.__oslogstring: 0x7626c
   __TEXT.__swift5_builtin: 0x64
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__swift5_proto: 0x5c
   __TEXT.__swift5_types: 0x34
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__gcc_except_tab: 0x20b7c
+  __TEXT.__gcc_except_tab: 0x20ba0
   __TEXT.__ustring: 0x588
   __TEXT.__unwind_info: 0x150d0
   __TEXT.__eh_frame: 0x6c8

   __DATA_CONST.__objc_arraydata: 0x1ae0
   __AUTH_CONST.__auth_got: 0x2490
   __AUTH_CONST.__const: 0x18308
-  __AUTH_CONST.__cfstring: 0x4cf80
+  __AUTH_CONST.__cfstring: 0x4cfa0
   __AUTH_CONST.__objc_const: 0x673a8
   __AUTH_CONST.__objc_intobj: 0x4c80
   __AUTH_CONST.__objc_arrayobj: 0x12d8

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 26490
   Symbols:   59626
-  CStrings:  45111
+  CStrings:  45113
 
Functions:
~ -[PLAssetsdResourceService updateInternalResourcePath:objectURI:sandboxExtension:reply:] : 1404 -> 1644
~ +[PLAssetsdResourceService(Internal) reconnectResource:atURL:error:] : 528 -> 804
CStrings:
+ "Opening %@ for reconnect failed with error %@"
+ "Reconnect attempt failed because path is not a file"
+ "Refusing to bind a resource to a path the client can't read"
- "Get file size for %@ failed with error %@"
```
