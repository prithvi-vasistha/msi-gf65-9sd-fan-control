# msi-fan-control

Fan control for the MSI GF65 Thin 9SD (MS-16W1, EC firmware `16W1EMS1.103`) on CachyOS.

This is the Linux equivalent of MSI Dragon Center's **Cooler Boost** button, plus an
automatic mode that boosts when the machine gets hot or a process eats the CPU, and
drops back once it cools down.

## What is installed

| Path | Purpose |
| --- | --- |
| `msi-ec-dkms-git` (pacman) | Upstream [BeardOverflow/msi-ec](https://github.com/BeardOverflow/msi-ec) driver, built via DKMS for every installed kernel |
| `/usr/local/lib/msi-fan-control/msi-fand` | Root daemon; owns all EC writes, serves a unix socket |
| `/usr/local/bin/msi-fan` | CLI client |
| `/usr/local/bin/msi-fan-gui` | GTK4/libadwaita GUI |
| `/etc/systemd/system/msi-fand.service` | Starts the daemon at boot |
| `/etc/msi-fan-control.conf` | Auto-mode thresholds |
| `/usr/share/applications/msi-fan-control.desktop` | "MSI Fan Control" in the app grid |

The in-tree `msi_ec` module does **not** support this laptop's firmware — it fails at boot
with `Firmware version is not supported: '16W1EMS1.103'`. The DKMS build installs to
`updates/dkms/`, which `depmod` prefers, so the working driver wins automatically.

## GUI

Open **MSI Fan Control** from the app grid, or run `msi-fan-gui`.
Right-clicking the app icon also gives direct *Fans to Max* / *Fans to Normal* actions.

## CLI

```
msi-fan status     # temps, fan %, mode, busiest process
msi-fan max        # cooler boost on, fans flat out
msi-fan normal     # firmware auto curve
msi-fan auto       # daemon decides (default)
msi-fan watch      # live view
msi-fan set temp_high=75 proc_cores=1.5
```

No `sudo` needed: the socket `/run/msi-fan-control.sock` is `root:wheel 0660`.

## Auto mode

Boost turns **on** when either:
- the hottest sensor reaches `temp_high`, or
- one process uses `proc_cores` or more CPU cores for `heavy_secs` seconds **and**
  temperature is already at `temp_arm`.

Boost turns **off** only after temperature has been at or below `temp_low` with no heavy
process for `cool_down` seconds. The two-threshold gap prevents the fans oscillating.

Defaults (`/etc/msi-fan-control.conf`):

```json
{
  "temp_high": 80, "temp_arm": 70, "temp_low": 65,
  "proc_cores": 2.0, "heavy_secs": 8, "cool_down": 25,
  "poll_interval": 2.0
}
```

Verified transitions under a 6-thread load:

```
cooler_boost -> on  (95C >= 85C)
cooler_boost -> off (cooled to 53C)
```

## Notes

- GPU temperature reads `n/a` while the dGPU is powered down by runtime PM. It appears
  once the NVIDIA card wakes.
- `cpu/realtime_fan_speed` reports the firmware curve's *target* duty, not actual RPM, so
  it stays put while boost is active even though the fans are audibly at full speed. The
  `cooler_boost` attribute is the authoritative indicator.
- Stopping the service turns boost off and returns control to the firmware curve.
- Kernel upgrades rebuild the module automatically through DKMS.

## Troubleshooting

```
systemctl status msi-fand
journalctl -u msi-fand -f
cat /sys/devices/platform/msi-ec/cooler_boost
dkms status
```
