[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### Driver

- [Module Extraction](./Howto-Driver-Module-Extraction).
- [Log](./Howto-Driver-Log).

**Driver generic options:**

| Preferences Key | Apple NVRAM boot-args | Description |
| --- | --- | --- |
| Debug | -`<driver-name>`Debug | With additional log messages. |
| Off | -`<driver-name>`Off | Disable this driver. |
| SaveLogToFile | -`<driver-name>`SaveLogToFile | Save log to file ('`<driver-name>`Log.txt' at the same path as '`<driver-name>`.efi' / ESP as a fallback). |
| SaveLogToDeviceTree | -`<driver-name>`SaveLogToDeviceTree | Save log to DeviceTree ('IODeviceTree:/efi/platform/`<driver-name>`Log'). |
| SaveLogToNvram | -`<driver-name>`SaveLogToNvram | Save log to Nvram ('`<driver-guid>`:`<driver-name>`Log'). |

**Driver will start to look for user config with following sequences:**

| # | Key | Description |
| --- | --- | --- |
| 1 | nvram | Default is set by driver (after successfully reading user config). But user may manually to do so. Its locate in 'AppleBootGuid (`7C436110-AB2A-4BBB-A880-FE41995C9F82`)' with '`<driver-guid>`:`<driver-name>`' key.
| 2 | disk | Driver will read '`<driver-name>`.plist' as user config from the same path as `<driver-name>`.efi.
| 3 | rom | Mainly as template / fallback, when driver cannot found valid user config in nvram / disk.

**Register this driver, from shell:**

```
bcfg driver add N <driver-name>.efi <driver-name>
```
