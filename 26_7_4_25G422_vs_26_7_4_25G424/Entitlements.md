## 🔑 Entitlements

### filesystem

### Maps

> `/System/Applications/Maps.app/Contents/MacOS/Maps`

```diff

 	<true/>
 	<key>com.apple.maps.model-access</key>
 	<true/>
+	<key>com.apple.maps.suggestions.donations</key>
+	<true/>
+	<key>com.apple.maps.suggestions.predictions</key>
+	<true/>
 	<key>com.apple.maps.suggestions.signalpipeline</key>
 	<true/>
+	<key>com.apple.maps.suggestions.sources</key>
+	<true/>
 	<key>com.apple.mobileactivationd.device-identifiers</key>
 	<true/>
 	<key>com.apple.mobileactivationd.spi</key>

```
### systemkeychain

> `/usr/sbin/systemkeychain`

```diff

 <dict>
 	<key>com.apple.private.security.storage.SystemKeychain</key>
 	<true/>
+	<key>com.apple.private.securityd.keychain-master-key-extraction</key>
+	<true/>
 </dict>
 </plist>
 

```


