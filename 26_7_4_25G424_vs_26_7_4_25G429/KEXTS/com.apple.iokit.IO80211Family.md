## com.apple.iokit.IO80211Family

> `com.apple.iokit.IO80211Family`

```diff

 1566.7.0.0.0
   __TEXT.__os_log: 0x9947
   __TEXT.__const: 0x12fe8
-  __TEXT.__cstring: 0x9357d
-  __TEXT_EXEC.__text: 0x262bdc
+  __TEXT.__cstring: 0x935df
+  __TEXT_EXEC.__text: 0x262d20
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x5a60
   __DATA.__common: 0x4490

   __DATA_CONST.__kalloc_var: 0xa00
   Functions: 12727
   Symbols:   16632
-  CStrings:  14428
+  CStrings:  14430
 
Functions:
~ __ZN23IO80211VirtualInterface11bpfTapInputEP6__mbufjPvm : 556 -> 880
~ __ZN23IO80211VirtualInterface11bpfTapInputEP13IO80211BufferjPvm -> __ZN23IO80211VirtualInterface8logDebugEyPKcz : 256 -> 120
~ __ZN23IO80211VirtualInterface12sendToBpfTapEP13IO80211BufferjPvm -> __ZN23IO80211VirtualInterface11bpfTapInputEP13IO80211BufferjPvm : 492 -> 256
~ __ZN23IO80211VirtualInterface24peerToPeerConfigureIfnetEv -> __ZN23IO80211VirtualInterface12sendToBpfTapEP13IO80211BufferjPvm : 440 -> 492
~ __ZN23IO80211VirtualInterface14configureIfnetEv -> __ZN23IO80211VirtualInterface24peerToPeerConfigureIfnetEv : 356 -> 440
~ __ZN23IO80211VirtualInterface16dequeueTxPacketsEP15TxPacketRequest -> __ZN23IO80211VirtualInterface14configureIfnetEv : 212 -> 356
~ __ZN23IO80211VirtualInterface35storeProcessNameAndIoctlInformationEm -> __ZN23IO80211VirtualInterface16dequeueTxPacketsEP15TxPacketRequest : 968 -> 212
~ __ZN23IO80211VirtualInterface17storeIoctlInArrayEP7OSArrayP8OSNumber -> __ZN23IO80211VirtualInterface35storeProcessNameAndIoctlInformationEm : 356 -> 968
~ __ZN23IO80211VirtualInterface8logDebugEyPKcz -> __ZN23IO80211VirtualInterface17storeIoctlInArrayEP7OSArrayP8OSNumber : 120 -> 356
CStrings:
+ "%s::%s dropping oversized mbuf chain (aflen %zu + mbuf_len %zu exceeds capacity %zu)\n"
+ "Nov 20 2026 15:48:46"
+ "bpfTapInput"
- "Nov 17 2026 20:52:48"
```
