## UserNotifications

> `/System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications`

```diff

 640.6.5.100.0
-  __TEXT.__text: 0x3504c
+  __TEXT.__text: 0x35688
   __TEXT.__auth_stubs: 0x4a0
-  __TEXT.__objc_methlist: 0x3740
+  __TEXT.__objc_methlist: 0x3798
   __TEXT.__cstring: 0x3437
   __TEXT.__const: 0xd8
   __TEXT.__oslogstring: 0x1ff4
   __TEXT.__gcc_except_tab: 0x248
   __TEXT.__dlopen_cstrs: 0x8a
-  __TEXT.__unwind_info: 0xd68
-  __TEXT.__objc_classname: 0x9ad
-  __TEXT.__objc_methname: 0x9651
+  __TEXT.__unwind_info: 0xd88
+  __TEXT.__objc_classname: 0x9c0
+  __TEXT.__objc_methname: 0x9705
   __TEXT.__objc_methtype: 0x12ea
-  __TEXT.__objc_stubs: 0x5080
+  __TEXT.__objc_stubs: 0x5140
   __DATA_CONST.__got: 0x3b0
   __DATA_CONST.__const: 0x350
   __DATA_CONST.__objc_classlist: 0x1a0
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c40
+  __DATA_CONST.__objc_selrefs: 0x1c78
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x130
   __AUTH_CONST.__auth_got: 0x260

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1372
-  Symbols:   2914
-  CStrings:  2033
+  Functions: 1378
+  Symbols:   2926
+  CStrings:  2041
 
Symbols:
+ -[UNNotification(ClientSanitization) clientSanitizedNotification]
+ -[UNNotificationContent(ClientSanitization) clientSanitizedContent]
+ -[UNNotificationRequest(ClientSanitization) clientSanitizedRequest]
+ -[_UNNotificationCommunicationContext(ClientSanitization) clientSanitizedCommunicationContext]
+ -[_UNNotificationContact(ClientSanitization) clientSanitizedContact]
+ -[_UNNotificationContact(ClientSanitization) hasResolvedContactProperties]
+ __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ __OBJC_$_INSTANCE_METHODS_UNNotification(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INSendMessageIntent|UserNotifications_UNNotificationAttributedMessageContext|UserNotifications_INStartCallIntentIntent|UserNotifications_INStartCallIntentIntent|ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationRequest(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(ClientSanitization|DEPRECATED)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ _objc_msgSend$clientSanitizedCommunicationContext
+ _objc_msgSend$clientSanitizedContact
+ _objc_msgSend$clientSanitizedContent
+ _objc_msgSend$clientSanitizedRequest
+ _objc_msgSend$hasResolvedContactProperties
+ _objc_msgSend$initWithCapacity:
- __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
- __OBJC_$_INSTANCE_METHODS_UNNotification
- __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INSendMessageIntent|UserNotifications_UNNotificationAttributedMessageContext|UserNotifications_INStartCallIntentIntent|UserNotifications_INStartCallIntentIntent)
- __OBJC_$_INSTANCE_METHODS_UNNotificationRequest
- __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(DEPRECATED)
- __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
CStrings:
+ "ClientSanitization"
+ "clientSanitizedCommunicationContext"
+ "clientSanitizedContact"
+ "clientSanitizedContent"
+ "clientSanitizedNotification"
+ "clientSanitizedRequest"
+ "hasResolvedContactProperties"
+ "initWithCapacity:"
```
