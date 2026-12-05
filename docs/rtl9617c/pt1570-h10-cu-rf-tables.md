# PT1570-H10-CU 2.5G radio tables

On the PT1570-H10-CU 2.5G, OpenWrt selects the radio tables at probe.
A calibration cell with a matching June 2026 OEM profile selects the
June 2026 tables. Other cells, including standard factory images, use
the existing tables. Either profile uses the device's own calibration.

The optional OEM profile is the six-byte `PT57` record at offset
`0x11c` within the radio calibration cell. The profile byte is `1`. The
FEM byte is `0xee` for the RTL8852CE at RFE 54 and `0x11` for the
RTL8192XBE at RFE 50. The board and AP variant must match.

For troubleshooting or a device with no recorded profile, set this
module option in `/etc/modules.conf` and reboot.

```text
options rtw89_core pt1570_oem_2026_tables=1
```

Set the option to `0` for the existing tables. Remove the option or set it
to `-1` for automatic selection. On an initramfs build, include the option
in the image to apply it at boot.

To confirm the June 2026 profile, check the per-radio initialization log.

```sh
dmesg | grep -F 'PT1570: June 2026 OEM RF tables'
```
