## DoNotDisturbServer

> `/System/Library/PrivateFrameworks/DoNotDisturbServer.framework/Versions/A/DoNotDisturbServer`

```diff

 468.6.4.100.0
-  __TEXT.__text: 0xccd14
+  __TEXT.__text: 0xcd298
   __TEXT.__auth_stubs: 0x1140
-  __TEXT.__objc_methlist: 0xa648
+  __TEXT.__objc_methlist: 0xa658
   __TEXT.__const: 0x550
-  __TEXT.__cstring: 0x83d4
-  __TEXT.__oslogstring: 0xfc30
-  __TEXT.__gcc_except_tab: 0xd84
+  __TEXT.__cstring: 0x8464
+  __TEXT.__oslogstring: 0xfd10
+  __TEXT.__gcc_except_tab: 0xd98
   __TEXT.__constg_swiftt: 0x14c
   __TEXT.__swift5_typeref: 0x150
   __TEXT.__swift5_reflstr: 0xa6

   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x2c
-  __TEXT.__unwind_info: 0x27b8
+  __TEXT.__unwind_info: 0x27d0
   __TEXT.__eh_frame: 0x530
   __TEXT.__objc_classname: 0x290e
-  __TEXT.__objc_methname: 0x19158
-  __TEXT.__objc_methtype: 0x7650
-  __TEXT.__objc_stubs: 0xfca0
+  __TEXT.__objc_methname: 0x19198
+  __TEXT.__objc_methtype: 0x7660
+  __TEXT.__objc_stubs: 0xfd40
   __DATA_CONST.__got: 0xda8
   __DATA_CONST.__const: 0x9d0
   __DATA_CONST.__objc_classlist: 0x5e8
   __DATA_CONST.__objc_catlist: 0x138
   __DATA_CONST.__objc_protolist: 0x3d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x49e8
+  __DATA_CONST.__objc_selrefs: 0x4a10
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x3d0
   __DATA_CONST.__objc_arraydata: 0x330
   __AUTH_CONST.__auth_got: 0x8b0
   __AUTH_CONST.__const: 0x2e48
-  __AUTH_CONST.__cfstring: 0x7040
+  __AUTH_CONST.__cfstring: 0x70e0
   __AUTH_CONST.__objc_const: 0x24ef8
   __AUTH_CONST.__objc_intobj: 0x2d0
   __AUTH_CONST.__objc_dictobj: 0x488

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3737
-  Symbols:   8901
-  CStrings:  6182
+  Functions: 3739
+  Symbols:   8908
+  CStrings:  6192
 
Symbols:
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
+ _DNDSLoggableDeviceIdentifier
+ _objc_msgSend$_dnds_logWithType:message:
+ _objc_msgSend$canSend
+ _objc_msgSend$isCloudConnected
+ _objc_msgSend$modelIdentifier
+ _objc_msgSend$serviceName
Functions:
~ -[DNDSModernAssertionSyncManager syncService:didReceiveMessage:withVersionNumber:messageType:fromDeviceIdentifier:] : 400 -> 456
+ _DNDSLoggableDeviceIdentifier
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
~ -[DNDSPairedDeviceStateMonitor _queue_updateCloudDevices] : 1460 -> 1412
~ -[DNDSPairedDeviceStateMonitor service:nearbyDevicesChanged:] : 236 -> 436
~ -[DNDSPairedDeviceStateMonitor service:devicesChanged:] : 264 -> 464
~ -[DNDSIDSSyncService service:account:incomingMessage:fromID:context:] : 944 -> 1108
~ ___55-[DNDSRemoteServiceProvider handleMeDeviceStateUpdate:]_block_invoke : 400 -> 404
~ ___112-[DNDSIDSSyncEngine syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:]_block_invoke.cold.2 : 116 -> 212
~ ___65-[DNDSModernAssertionSyncManager updateDevices:force:shouldFuzz:]_block_invoke.cold.1 : 180 -> 172
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.1 : 76 -> 80
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.2 : 100 -> 176
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.3 : 96 -> 100
~ -[DNDSModernAssertionSyncManager _queue_handleMessage:withVersionNumber:fromDeviceIdentifier:].cold.1 : 96 -> 100
~ -[DNDSModernAssertionSyncManager _queue_handleMessage:withVersionNumber:fromDeviceIdentifier:].cold.3 : 76 -> 148
~ ___80-[DNDSModernAssertionSyncManager _queue_sendStateSnapshotToPairedDevices:force:]_block_invoke.94.cold.1 : 76 -> 80
~ ___80-[DNDSModernAssertionSyncManager _queue_sendStateSnapshotToPairedDevices:force:]_block_invoke.100.cold.1 : 212 -> 204
~ -[DNDSModernAssertionSyncManager _loadMetadataFromBackingStore].cold.1 : 76 -> 80
~ -[DNDSModernAssertionSyncManager _saveMetadataToBackingStore].cold.1 : 76 -> 80
CStrings:
+ "%{public}@: deviceIdentifier=%{public}@, model=%{public}@, build=%{public}@, isLocallyPaired=%{BOOL}d, isActive=%{BOOL}d, isConnected=%{BOOL}d, isNearby=%{BOOL}d, isCloudConnected=%{BOOL}d, device=%{private}@"
+ "<unresolved IDS sender>"
+ "Cloud devices changed; monitor=%{public}@, previousDevices=%{private}@, devices=%{private}@"
+ "Current DND sync status: cloud devices=%{private}@, settings=%{public}@"
+ "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{private}@, connection=%{public}@"
+ "Device class was invalid, deviceType=%ld"
+ "Device protocol version was invalid"
+ "Devices changed"
+ "Devices changed, count=%lu"
+ "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "Nearby devices changed"
+ "Nearby devices changed, count=%lu"
+ "Paired devices updated; monitor=%{public}@, previousDevice=%{private}@, device=%{private}@"
+ "Received message from sync service; syncService=%p, message=%{private}@, versionNumber=%lu, deviceIdentifier=%{public}@"
+ "Received sync data: service=%{public}@, account=%{private}@, accountServiceName=%{public}@, accountIsActive=%{BOOL}d, accountCanSend=%{BOOL}d, identifier=%{public}@, message=%{private}@, fromID=%{private}@, deviceIdentifier=%{public}@, context=%{private}@"
+ "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{private}@"
+ "Send sync data: identifier=%{public}@; Destinations: %{private}@"
+ "_dnds_logWithType:message:"
+ "canSend"
+ "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "isCloudConnected"
+ "modelIdentifier"
+ "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "serviceName"
+ "v28@0:8C16@20"
- "Cloud devices changed; monitor=%{public}@, previousDevices=%{public}@, devices=%{public}@"
- "Current DND sync status: cloud devices=%{public}@, settings=%{public}@"
- "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{public}@, connection=%{public}@"
- "Device class was invalid: device=%{public}@"
- "Device protocol version was invalid: device=%{public}@"
- "Devices changed, devices=%{public}@"
- "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "Nearby devices changed, devices=%{public}@"
- "Paired devices updated; monitor=%{public}@, previousDevice=%{public}@, device=%{public}@"
- "Received message from sync service; syncService=%p, message=%{public}@, versionNumber=%lu, deviceIdentifier=%{public}@"
- "Received sync data: service=%{public}@, account=%{public}@, identifier=%{public}@, message=%{public}@, deviceIdentifier=%@, context=%{public}@"
- "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{public}@"
- "Send sync data: identifier=%{public}@; Destinations: %@"
- "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
```
