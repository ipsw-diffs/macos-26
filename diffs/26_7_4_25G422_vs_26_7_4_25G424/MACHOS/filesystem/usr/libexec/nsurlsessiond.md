## nsurlsessiond

> `/usr/libexec/nsurlsessiond`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__got`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3860.700.1.0.0
-  __TEXT.__text: 0x6bab0
-  __TEXT.__auth_stubs: 0xde0
+3860.700.1.1.1
+  __TEXT.__text: 0x6c360
+  __TEXT.__auth_stubs: 0xe20
   __TEXT.__delay_helper: 0x14c
   __TEXT.__objc_stubs: 0x8a00
   __TEXT.__objc_methlist: 0x31ac
   __TEXT.__const: 0x258
-  __TEXT.__gcc_except_tab: 0xe438
+  __TEXT.__gcc_except_tab: 0xe554
   __TEXT.__objc_methname: 0xb61d
   __TEXT.__objc_classname: 0x527
   __TEXT.__objc_methtype: 0x2013
-  __TEXT.__cstring: 0x31ae
-  __TEXT.__oslogstring: 0xddc7
-  __TEXT.__unwind_info: 0x2200
-  __DATA_CONST.__auth_got: 0x708
+  __TEXT.__cstring: 0x352e
+  __TEXT.__oslogstring: 0xe0bf
+  __TEXT.__unwind_info: 0x2218
+  __DATA_CONST.__auth_got: 0x728
   __DATA_CONST.__got: 0x5d8
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x1340
-  __DATA_CONST.__cfstring: 0x13e0
+  __DATA_CONST.__const: 0x1550
+  __DATA_CONST.__cfstring: 0x1600
   __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xe8

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 1134
-  Symbols:   419
-  CStrings:  2965
+  Functions: 1136
+  Symbols:   423
+  CStrings:  3017
 
Symbols:
+ _SecTaskCopySigningIdentifier
+ _SecTaskGetCodeSignStatus
+ _csops_audittoken
+ _strerror
CStrings:
+ "0x%08x (%@)"
+ "CS_ADHOC"
+ "CS_CHECK_EXPIRATION"
+ "CS_DATAVAULT_CONTROLLER"
+ "CS_DEBUGGED"
+ "CS_DEV_CODE"
+ "CS_ENFORCEMENT"
+ "CS_ENTITLEMENTS_VALIDATED"
+ "CS_EXEC_INHERIT_SIP"
+ "CS_EXEC_SET_ENFORCEMENT"
+ "CS_EXEC_SET_HARD"
+ "CS_EXEC_SET_KILL"
+ "CS_FORCED_LV"
+ "CS_GET_TASK_ALLOW"
+ "CS_HARD"
+ "CS_INSTALLER"
+ "CS_INVALID_ALLOWED"
+ "CS_KILL"
+ "CS_KILLED"
+ "CS_LINKER_SIGNED"
+ "CS_NO_UNTRUSTED_HELPERS"
+ "CS_NVRAM_UNRESTRICTED"
+ "CS_PLATFORM_BINARY"
+ "CS_PLATFORM_PATH"
+ "CS_REQUIRE_LV"
+ "CS_RESTRICT"
+ "CS_RUNTIME"
+ "CS_SIGNED"
+ "CS_VALID"
+ "CS_VALIDATION_CATEGORY_APP_STORE"
+ "CS_VALIDATION_CATEGORY_DEVELOPER_ID"
+ "CS_VALIDATION_CATEGORY_DEVELOPMENT"
+ "CS_VALIDATION_CATEGORY_ENTERPRISE"
+ "CS_VALIDATION_CATEGORY_INVALID"
+ "CS_VALIDATION_CATEGORY_LOCAL_SIGNING"
+ "CS_VALIDATION_CATEGORY_NONE"
+ "CS_VALIDATION_CATEGORY_OOPJIT"
+ "CS_VALIDATION_CATEGORY_PLATFORM"
+ "CS_VALIDATION_CATEGORY_ROSETTA"
+ "CS_VALIDATION_CATEGORY_TESTFLIGHT"
+ "Client %{public}@ (pid %d) validation category %{public}@, csFlags %{public}@"
+ "Failed to create secure task to read identity tier. Treating client as unsigned"
+ "Failed to read validation category for %@, error: %s. Treating client as unsigned"
+ "NDNWSession <%{public}@> Client tried to set an SZExtractor but is not a platform binary and is missing the %@ entitlement"
+ "NDNWSession <%{public}@> Client tried to set an SZExtractor via resume data but is not a platform binary and is missing the %@ entitlement"
+ "NDSession <%{public}@> Client tried to set an SZExtractor but is not a platform binary and is missing the %@ entitlement"
+ "NDSession <%{public}@> Client tried to set an SZExtractor via resume data but is not a platform binary and is missing the %@ entitlement"
+ "UNKNOWN(%u)"
+ "UNKNOWN(0x%08x)"
+ "com.apple.private.nsurlsession.custom-extractor"
+ "none"
+ "|"
```
