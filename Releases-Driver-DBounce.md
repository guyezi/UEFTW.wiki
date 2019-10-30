[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### DBounce

| Label | Value |
| --- | --- |
|`<driver-guid>` | F97ABEC7-BC15-4954-B4A7-83FC6323D27C |
|`<driver-name>` | DBounce |

> An UEFI driver to load all required drivers first before finally calling a chainloader.
Originally introduced by _Christoph Pfisterer_ (rEFIts author). The original source can be found [here](https://sourceforge.net/p/refit/code/HEAD/tree/trunk/refit/dbounce/).

Later I port this module to work with EDK2 with following changes (compared to original):

**Launch default shell by hotkey from known absolute path as (original) `FALLBACKSHELL` replacement.**

Default path would be `\Shellx64.efi` (to follow ASUS rule).

**In sequence drivers list option, instead of just scan and load specified drivers directory.**

DBounce will let you choose whether to:
- Scan and load specified drivers directory: `DriverPath`.
- Or to load in sequence drivers list option: `DriverList`.

**Suppress driver verbose log.**

If this option are set to `TRUE`, it will mute driver verbose screen print while loading.

**Hotkeys and Apple NVRAM boot-args support for options.**

Following hotkeys are available to use while booting:

|Key|Function|
| --- | --- |
| x | Disable this driver. |
| c | Clear previously stored nvram config (plus custom sets from config). |
| p | Skip binary patches. |
| s | Launch shell app (if exists) as chainloader replacement. |

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config**:

```xml
<dict>
  <key>DriverPath</key>
  <string>\EFI\DDriver</string>
  <key>DriverList</key>
  <array>
    <string>\EFI\DDriver\Driver-1.efi</string>
    <string>AB6CE992-BABE-FACE-A414-0FEAA3904504</string>
    <string>KernextPatcher</string>
  </array>
  <key>LoaderPath</key>
  <string>\EFI\Loader.efi</string>
  <key>ShellPath</key>
  <string>\EFI\Shellx64.efi</string>
  <key>NoVerbose</key>
  <true/>
  <key>PatchMatchingPdbName</key>
  <true/>
  <key>AllowDeadFaceFromFv</key>
  <true/>
  <key>Patches</key>
  <array>
    <dict>
      <key>Comment</key>
      <string>Oz XMASS smbios installer fix</string>
      <key>Disabled</key>
      <false/>
      <key>Find</key>
      <data>
      SIsFIUIBAA+3SAZmiUsG
      </data>
      <key>Name</key>
      <string>Ozmosis</string>
      <key>Replace</key>
      <data>
      PmbHQwYAAJCQkJCQkJCQ
      </data>
    </dict>
  </array>
  <key>ClearNvram</key>
  <dict>
    <key>7C436110-AB2A-4BBB-A880-FE41995C9F82</key>
    <array>
      <string>efi-boot-device</string>
      <string>efi-boot-device-data</string>
    </array>
    <key>158DEF5A-F656-419C-B027-7A3192C079D2</key>
    <array>
      <string>ShellOpt</string>
    </array>
  </dict>
  <key>Preferences</key>
  <dict>
    <key>Debug</key>
    <true/>
    <key>Off</key>
    <true/>
    <key>SaveLogToFile</key>
    <true/>
    <key>SaveLogToNvram</key>
    <false/>
  </dict>
</dict>
```

| Key | Description |
| --- | --- |
| DriverPath | Scan and load drivers from specified directory. **Other than uefi driver type will be rejected**. |
| DriverList | Sequenced drivers list to load. **With given drivers list, the specified drivers directory (DriverPath) will be simply ignored**. |
| LoaderPath | Chainloader path. **Other than uefi application type will be rejected**. |
| ShellPath | Custom Shell path. |
| NoVerbose | Suppress driver verbose log. |
| ClearNvram | Key are nvram guid, followed by array of nvram keys / labels to clear. |
| PatchMatchingPdbName | Preferred for looking matches `Patches -> Name` prop in [PdbName](http://www.debuginfo.com/articles/debuginfomatch.html#pdbfiles) (fallback to FilePath if none). |
| AllowDeadFaceFromFv | AutoLoad images from Fv with `DEADFACE-XXXX-XXXX-XXXX-XXXXXXXXXXXX` guid masked. |
| Patches | Array of efi to patch. |
| (*) | Plus some of generic options ([>>>](./Howto-Driver)). |

**Config:DriverList**

From example above we have 3 drivers in DriverList:

| Path | Description |
| --- | --- |
| \EFI\DDriver\Driver-1.efi | Driver is on HDD |
| AB6CE992-BABE-FACE-A414-0FEAA3904504 | Driver is on FV |
| KernextPatcher | Driver is on FV |

**Config:AllowDeadFaceFromFv**

The Image must be in `EFI_FV_FILETYPE_FREEFORM` type with Pe32 bin in `EFI_SECTION_RAW`.

[[assets/deadface.png]]

**Indicator**

Stoled from _CodeRush_ [CrScreenshotDxe](/LongSoft/CrScreenshotDxe), will appear as a small square on top-left corner of your screen while booting:

| Color | Description |
| --- | --- |
| White | DBounce are initialised. |
| Green | DBounce are enable. |
| Red | DBounce are disable. |
| Orange | Some of hotkey were executed. |

**Credits goes to:**

_Christoph Pfisterer_ + _CodeRush_ for codes, and _modbin_ for pointing to this useful driver.
