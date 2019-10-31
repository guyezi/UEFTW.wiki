[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

[[assets/BeepBeep.jpg]]

### BeepBeep

| Label | Value |
| --- | --- |
| `<driver-guid>` | E509B49D-B273-4DF6-992F-4FBE3A671467 |
| `<driver-name>` | BeepBeep |

> An UEFI driver to manage a WAVE audio to be played with [AudioDxe](https://github.com/Goldfish64/AudioPkg) _(which need to be loaded first)_.

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config**

```xml
<dict>
  <key>AudioFileName</key>
  <string>Beep.wav</string>
  <key>AudioIoPortIndex</key>
  <integer>1</integer>
  <key>AudioIoDevicePath</key>
  <string>PciRoot(0x0)/Pci(0x1B,0x0)</string>
  <key>AudioVolume</key>
  <integer>90</integer>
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
  <key>StartPlaybackOnEvent</key>
  <integer>0</integer>
</dict>
```

| Key | Description |
| --- | --- |
| AudioFileName | Default to "`<driver-name>`.wav" or "\\EFI\\`<driver-name>`.wav". |
| AudioIoPortIndex | Selected AudioIo port. |
| AudioIoDevicePath | AudioIo DevicePath. |
| AudioVolume | Valid value `0` - `100`. |
| StartPlaybackOnEvent | `0`: StartPlaybackOnBoot (Default)<br/>`1`: StartPlaybackOnApplication<br/>`2`: StartPlaybackOnAppleBoot |

[[assets/multirows.png]]

- If none of valid `AudioFileName` found, will fallback to seek any valid `WAVE` format in `EFI_SECTION_RAW`.
- Apple nvram "`BootAudio`" sets to "`0`" will disable `AudioDxe`.
- Apple nvram "`SystemAudioVolume`" sets to "`0`" - "`100`" will override "`AudioVolume`".

**Credits goes to:**

_dmazar_, _Goldfish64_, _Ozmosis and Clover devs_.
