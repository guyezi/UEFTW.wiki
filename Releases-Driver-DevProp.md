[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### DevProp

| Label | Value |
| --- | --- |
| `<driver-guid>` | FEA827B8-C87A-4EEA-B7AB-DF586AF23637 |
| `<driver-name>` | DevProp |

> DevProp is a **Darwin** `DevicePathPropertyDatabase` protocol wrapper to work with Apple 'device properties' with additional requirement Apple `DevicePathPropertyDatabase` driver need to be loaded first ([>>>](https://gist.github.com/cecekpawon/e38bda384ff115f09e638482849deb2d)).

DevProp will try to look for file (below) with following order:

1. device-properties.bin
2. device-properties.hex
3. device-properties.plist

If nothing found, DevProp will parse value(s) from config plist.

Use mcmatrix's gfxutil to convert device-properties format:

```
   .plist
     / \
    /   \
.hex -- .bin
```

Optionally look and parse `pci.ids` ([>>>](https://pci-ids.ucw.cz/)) for devices list.

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config**

```xml
<dict>
  <key>DeviceProperties</key>
  <dict>
    <key>PciRoot(0x0)</key>
    <dict>
      <key>Label</key>
      <data></data>
    </dict>
  </dict>
  <key>HexProperties</key>
  <string></string>
  <key>Preferences</key>
  <dict>
    <key>Debug</key>
    <false/>
    <key>Off</key>
    <false/>
    <key>SaveLogToFile</key>
    <true/>
    <key>SaveLogToDeviceTree</key>
    <false/>
    <key>SaveLogToNvram</key>
    <false/>
  </dict>
</dict>
```

| Key | Description |
| --- | --- |
| DeviceProperties | Dict (Array) of device properties. The format similar to Apple device-properties.plist. Accepted tag for value: `<data/>`, `<string/>`, `<integer/>`. Will be ignored / overriden by HexProperties value / device-properties (`.bin` \| `.hex` \| `.plist`) file. |
| HexProperties | Hex string (EFIString) of Apple device-properties.bin. Will be ignored / overridden by device-properties (`.bin` \| `.hex` \| `.plist`) file. |

**Credits goes to:**

_CupertinoNet_, _Lukas Wunner_, _mcmatrix_, _fpmurphy_, and _Clover devs_.
