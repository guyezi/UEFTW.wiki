[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### Module Extraction

To extract module(s) from FV file / release:

Please use [UEFITool](/LongSoft/UEFITool) to extract the driver (section).

| Section | Description |
| --- | --- |
| PE32 image | Contain efi binary. |
| Raw | Contain default config plist. |

## Image

**As ffs**

[[assets/extract_module_ffs.png]]

**As efi**

[[assets/extract_module_efi.png]]

## Plist

The default plist mainly as template / fallback, when driver cannot found valid user config in nvram / disk. You can found it on `RAW section` of each driver image. Do **Extract body** to extract content and simply put back with **Replace body** after you have done editing.

**You can also use it as main plist without any config on disk**.

[[assets/def_plist.png]]
