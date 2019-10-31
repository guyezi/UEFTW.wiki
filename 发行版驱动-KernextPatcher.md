[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### KernextPatcher

| Label | Value |
| --- | --- |
| `<driver-guid>` | 99665243-5AED-4D57-92AF-8C785FBC7558 |
| `<driver-name>` | KernextPatcher |

> KernextPatcher _(stand for Kernel & Kext Patcher)_ is a **Darwin** kernel & extensions patcher UEFI driver based on Clover Memfix by _dmazar_. This driver will try to hook ExitBootServices event and do patching booter and kernelcache including kexts and kernel it self.

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config**

```xml
<dict>
  <key>BlockKextCaches</key>
  <array>
    <string>com.apple.driver.AppleHDA</string>
  </array>
  <key>KextsToPatch</key>
  <array>
    <dict>
      <key>Comment</key>
      <string>ALC892 - 1</string>
      <key>Find</key>
      <data>
      ixnUEQ==
      </data>
      <key>Name</key>
      <string>com.apple.driver.AppleHDA</string>
      <key>Replace</key>
      <data>
      kgjsEA==
      </data>
      <key>MatchOS</key>
      <string>10.9-10.12</string>
    </dict>
  </array>
  <key>KernelToPatch</key>
  <array>
    <dict>
      <key>Comment</key>
      <string>startupExt</string>
      <key>Disabled</key>
      <true/>
      <key>Find</key>
      <data>
      voQAAQAxwOibEdH/
      </data>
      <key>MatchOS</key>
      <string>10.11,10.12</string>
      <key>Replace</key>
      <data>
      kJCQkEiJ3+gbBQAA
      </data>
    </dict>
  </array>
  <key>BooterToPatch</key>
  <array>
    <dict>
      <key>Comment</key>
      <string>UnlockSlideSupportForSafeModeAndCheckSlide</string>
      <key>Count</key>
      <integer>1</integer>
      <key>Disabled</key>
      <false/>
      <key>Find</key>
      <data>
      AUAAAMwBQAAA
      </data>
      <key>MatchOS</key>
      <string>10.12</string>
      <key>Replace</key>
      <data>
      /////8z/////
      </data>
      <key>Wildcard</key>
      <string>0xCC</string>
    </dict>
  </array>
  <key>WholePrelinked</key>
  <false/>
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
| BlockKextCaches | Array of kexts identifier to block. |
| KextsToPatch | Array of kexts to patch. |
| KernelToPatch | Array of kernel to patch. |
| BooterToPatch | Array of booter to patch. |
| WholePrelinked | Patch the whole prelinked / just kernel. |
| (*) | Plus some of generic options ([>>>](./Howto-Driver)). |

**Credits goes to:**

_dmazar_ and _Clover devs_.
