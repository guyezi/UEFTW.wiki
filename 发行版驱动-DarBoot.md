[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

[[assets/DarBoot.jpg]]

### DarBoot

| Label | Value |
| --- | --- |
| `<driver-guid>` | D796347F-48B9-4576-BF08-B98899A4BA45 |
| `<driver-name>` | DarBoot |

> An UEFI driver to seek known **Darwin** booter's path and put it into boot options.

Optionally load `AppleBootPolicy` driver need to be loaded first ([>>>](https://gist.github.com/cecekpawon/e38bda384ff115f09e638482849deb2d)).

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config**

```xml
<dict>
  <key>#DarwinDiskTemplate</key>
  <string></string>
  <key>#DarwinRecoveryDiskTemplate</key>
  <string></string>
  <key>#DarwinInstallerDiskTemplate</key>
  <string></string>
  <key>DeleteInvalidPath</key>
  <false/>
  <key>BootMenu</key>
  <false/>
  <key>Timeout</key>
  <integer>5</integer>
  <key>DeleteEntries</key>
  <array>
    <integer>0</integer>
    <string>Preboot</string>
  </array>
  <key>HideEntries</key>
  <array>
    <integer>2</integer>
    <string>Recovery</string>
  </array>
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
| DarwinDiskTemplate | Template for boot label. |
| DarwinRecoveryDiskTemplate | Template for recovery boot label. |
| DarwinInstallerDiskTemplate | Template for installer boot label. |
| DeleteInvalidPath | Delete invalid & duplicate entries. |
| DeleteEntries | Array contain boot entries to delete. `<integer/>` to delete matched BootNum. `<string/>` to delete matched Boot Path / Description. |
| HideEntries | Array contain boot entries to hide. `<integer/>` to hide matched BootNum. `<string/>` to hide matched Boot Path / Description. |
| BootMenu | Show BootMenu (0-9 Max). |
| Timeout | BootMenu Timeout in seconds. |

Known template placeholders:

- `$label`: Volume label.
- `$path`: booter path.
- `$platform`: Darwin.
- `$version`: Os version number string.
- `$build`: Os build version string.
- `$major`: Os major version number.
- `$minor`: Os minor version number.
- `$revision`: Os revision version number.

Ex for:

```xml
<dict>
  <key>DarwinRecoveryDiskTemplate</key>
  <string>$platform $label ($major-$minor-$revision | $build) on $path</string>
```

Will rendered as: `Darwin Recovery (10-13-6 | 17G65) on \2728FB71-33BF-4262-96BC-B6B4FF5C441C`.

**Credits goes to:**

_dmazar_, _CupertinoNet_, _Ozmosis and Clover devs_.
