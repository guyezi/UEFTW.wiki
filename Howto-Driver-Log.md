[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### Log

| Preferences Key | Apple NVRAM boot-args | Description |
| --- | --- | --- |
| Debug | -`<driver-name>`Debug | With additional log messages. |
| SaveLogToFile | -`<driver-name>`SaveLogToFile | Save log to file ('`<driver-name>`Log.txt' at the same path as '`<driver-name>`.efi' / ESP as a fallback). |
| SaveLogToDeviceTree | -`<driver-name>`SaveLogToDeviceTree | Save log to DeviceTree ('IODeviceTree:/efi/platform/`<driver-name>`Log'). |
| SaveLogToNvram | -`<driver-name>`SaveLogToNvram | Save log to Nvram ('`<driver-guid>`:`<driver-name>`Log'). |

Sample of bash script to dump driver log from DeviceTree

```sh
#!/bin/bash

label="KernextPatcherLog" # <driver-name>Log
cdir=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
cd "${cdir}"
log=$(LC_ALL=C ioreg -l -pIODeviceTree | \
sed -nE "s@.*${label}.*<([0-9a-fA-F]*)>.*@\1@p" | \
xxd -r -p)
echo "${log}" > "${cdir}/${label}.txt"
```
