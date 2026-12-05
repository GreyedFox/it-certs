# A+ 1201 | Mobile Device Hardware: Battery

## Keywords
- **Modular:** user-replaceable unit (latch/slide or a few screws); many modern devices are non-modular (internal, glued)
- **Li-ion:** liquid electrolyte, rigid casing, cheaper
- **Li-Po:** gel/polymer electrolyte, flexible pouch, thin devices, swells more visibly
- **No memory effect** (lithium); heat shortens lifespan
- **Charge cycle:** one full 0-100% discharge/charge
- **Design capacity vs full charge capacity:** health indicator
- **Swollen battery:** stop using, power off, don't puncture, recycle (e-waste)
- **RMA:** Return Merchandise Authorization; get RMA number for warranty return
- **OEM / compatible** replacement; **ESD** strap; disconnect AC + battery connector first
- **SDS:** handling and disposal info

## Replace When
- Swelling, short runtime, won't hold charge, sudden shutdowns, overheating, OS warning

## Commands

### Windows PowerShell (terminal output)
```powershell
Get-CimInstance Win32_Battery | Select Name, EstimatedChargeRemaining, BatteryStatus, EstimatedRunTime, Chemistry
(Get-CimInstance -Namespace root\wmi BatteryStaticData).DesignedCapacity
(Get-CimInstance -Namespace root\wmi BatteryFullChargedCapacity).FullChargedCapacity
```

### Windows CMD
```cmd
powercfg /batteryreport      :: HTML file (exam favorite)
powercfg /energy             :: HTML file
powercfg /list
powercfg /a
powercfg /requests
```

### Linux
```bash
upower -i $(upower -e | grep BAT)
acpi -b
cat /sys/class/power_supply/BAT0/{capacity,status,cycle_count,energy_full,energy_full_design}
```

### macOS
```bash
pmset -g batt
system_profiler SPPowerDataType
```

## Codes
- **BatteryStatus:** 1 discharging, 2 on AC, 3 full, 6 charging
- **Chemistry:** 6 Li-ion, 8 Li-Po