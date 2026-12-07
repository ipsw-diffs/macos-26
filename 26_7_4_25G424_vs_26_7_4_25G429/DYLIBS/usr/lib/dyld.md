## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff
CStrings:
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Fri Nov 20 15:07:39 PST 2026; root:libignition-58~38714/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Fri Nov 20 15:07:39 PST 2026; root:libignition-58~38714/libignition_core/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Wed Nov 11 21:49:55 PST 2026; root:libignition-58~38711/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Wed Nov 11 21:49:55 PST 2026; root:libignition-58~38711/libignition_core/RELEASE_ARM64E"
```
