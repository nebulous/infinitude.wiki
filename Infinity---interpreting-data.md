When data is read to or written from a device, it must have a way to address this data.  We refer to this entire address as a "register".  This nomenclature is taken from ModBUS, an industrial protocol.  It seems that this is always 3 bytes, and first byte is always 0x00.  Often times this first byte is ignored since we only assume it is part of the register address.

Entire registers are read or written at once. Most read and write requests originate from the thermostat; if a SAM is in the system it can originate read and write requests directed to the thermostat.

## Device Addresses

Each device class uses a fixed high nibble with instance index (0-F) in the low nibble: `address = (class << 4) + index`. The thermostat temporarily moves to `0x1F` during bus discovery.

| Device | CarBus Address | Notes |
|--------|---------------|-------|
| Thermostat (init) | `0x1F` | Thermostat re-addressed during discovery |
| Thermostat | `0x20` | Class 2, normal runtime address, bus master |
| Zone Sensor | `0x21`-`0x28` | Up to 8 zone sensors |
| Smart Sensor | `0x34` | Remote room sensor |
| IndoorUnit | `0x40` | Class 4, air handler/furnace |
| Fan Coil | `0x42` | Class 4, fan coil unit |
| OutdoorUnit | `0x50` | Class 5 -- may not respond to register reads |
| OutdoorUnit2 | `0x52` | Class 5, variable-speed heat pump |
| Zone Controller | `0x60` | Class 6, damper controller |
| NIM | `0x80` | Network Interface Module |
| SAM | `0x92` | System Access Module |
| Broadcast | `0xF1F1` | Broadcast address |

## Register Map

  | Register | Our Name  | Device Type | Fields | Notes |
  | ----- | ------------ | ----------- | ------ | ----- |
  | 0104  | DeviceInfo   | all         | char device[24], location[24], software[16], model[20], reference[12], serial[24] (120 bytes) | Row 4 of table 0x01 (DEVCONFG) |
  | 0202  | SysTime      | thermostat  | uint8 hour, minute | Stat writes every minute to broadcast address F1F1. Payload: HH MM SS |
  | 0203  | SysDate      | thermostat  | uint8 day, month, year | Written to broadcast. Payload: DD MM YY |
  | 0302  | OutdoorUnit2 | compressor | unknown[2]; uint16 outdoor_air_temp*16, unknown[2]; uint16 outdoor_coil_temp*16; unknown[2]; uint16 suction_temp*16; unknown[2]; uint16 superheat_temp*16; unknown[2]; uint16 unknown_temp*16; unknown[2]; uint16 discharge_temp*16 | Observed on 24VNA9. Temperatures are uint16 BE in 16ths of a degree F regardless of the configured display unit; the leading bytes are not a unit flag. |
  | 0303  | OutdoorUnit2 | compressor | unknown[2]; uint16 suction_pressure*16 | Observed on 24VNA9. Units of psi |
  | 0304  | OutdoorUnit2 | compressor | unknown[7]; uint8 line_voltage; unknown[8]; byte[10] cycles 0xEF-0xF5 | Possible operating mode byte at offset 10 |
  | 0305  | AirHandler05 | airhandler | unknown[2]; varies | Observed writes from thermostat to IndoorUnit |
  | 0306  | AirHandler06 | airhandler  | uint8 unknown; uint16 blower_rpm; uint16 indoor_airflow_cfm; unknown[5] | "all" airhandlers report blower RPM. Indoor Airflow CFM appears to update more frequent than 0316. |
  | 0307  | AirHandler07 | airhandler | uint8 hum_status; unknown[3] | On Bryant 987M, hum_status is 0x00 when connected humidifer is off, 0x01 when humidifier on |
  | 0308  | WriteDamper  | damper ctrl | uint8 damper_position_for_zone[8] | damper controller will ignore either first 4 or last 4 zones |
  | 030A  | IndoorUnit1  | sub-unit | 14 bytes constant payload | IndoorUnit reads from IndoorUnit1 sub-unit. Static config value. |
  | 030D  | SAM Status   | SAM        | uint8 faults[3], reserved[4] (?) | Observed: `3d 3e 3f 00 00 00 00` which represent fault codes 61 62 63, due to loss of SkyTel radio connection. Should be all 00's if no faults.  Thermostat polls SAM for this. |
  | 0316  | AirHandler16 | airhandler  | uint8 state, unknown[3]; uint16 airflow_cfm; uint8 unknown; uint16 static_pressure; *more unknowns* | some airhandlers do not report CFM airflow. state: 00=no_heat, 01=low_heat, 02=med_heat, 03=high_heat. static pressure in in-wc is static_pressure/65536 |
  | 0319  | ReadDamper  | damper ctrl | uint8 damper_position_for_zone[8] | either first 4 or last 4 zones will be 0xff (not present) |
  | 0402  | Furnace | 987M furnace | unknown[31]; uint8 gas_valve_percent; unknown[1] | gas_valve_percent (on a 987M) contains the percentage-open status of the furnace gas valve between 40 and 100%. it does NOT go to 0 when the gas valve is closed; you have to look at the 'state' variable in 0316 for that. |
  | 0420  | SAM Sync     | thermostat | 20 bytes | Row 32 of thermostat table 0x04 (SSSBCAST). SAM polls routinely but never observed as sync mechanism. Returns zeros. |
  | 0602  | OutdoorUnit2 | compressor | unknown | Polled every ~60s by thermostat |
  | 0604  | OutdoorUnit6 | compressor | unknown[2], uint16 compressor_rpm, *more unknowns* | Compressor RPM (observed on 186CNV cooling-only outdoor unit) |
  | 0604  | OutdoorUnit2 | compressor | uint16 pairs; first pair = current speed (~0/1500/2800/3650/4320/5400); remaining pairs = fixed speed table | Possible fan/compressor speed table (observed on 24VNA9 variable-speed) |
  | 0605  | OutdoorUnit2 | compressor | varies | Thermostat writes to OutdoorUnit2; paired with 060B writes |
  | 0608  | OutdoorUnit2 | compressor | byte 4=0/100 (demand%), byte 7=stage(2-5), byte 8=modulation(0-137) | Demand/stage indicator theory |
  | 060B  | OutdoorUnit2 | compressor | byte 5 = target temperature in degF (range 57-95 observed) | Written by thermostat ~0.5s after 0605. Setpoint theory (medium confidence) |
  | 060E  | OutdoorUnit2 | compressor | ~128 bytes | Large payload, high variability. Unknown encoding. |
  | 060F  | OutdoorUnit2 | compressor | unknown | Polled every ~30s |
  | 061E  | OutdoorUnit2 | compressor | 10 bytes constant `0f3f40000006000000` | Constant write from thermostat |
  | 061F  | OutdoorUnit2 | compressor | 84 bytes | Possible IEEE754 BE float32 at byte offset 4. 6 float values. See analysis below. |
  | 3B02  | SAM State    | thermostat/SAM | uint8 temp_for_zone[8], humidity_for_zone[8], unknown; int8 outdoor_air_temp; uint8 unoccupied_zones_bitmap, mode, unknown[5], zone_displayed | 29 bytes. SAM polls from thermostat; thermostat's SAMINFO cache. |
  | 3B03  | SAM Zones    | thermostat/SAM | uint8 fanmode_for_zone[8], zones_holding_bitmap, heat_setpoint_for_zone[8], cool_setpoint_for_zone[8], humidity_setpoint_for_zone[8], fan_auto_config, unknown; uint16 hold_duration_for_zone[8]; char name_for_zone[8][12] | 150 bytes. SAM actively writes this to thermostat as change notification. See SAM notification section. |
  | 3B04  | SAM Vacation | thermostat/SAM | uint8 vacation_active; uint16 days_times7; uint8 mintemp, maxtemp, minhumidity, maxhumidity, fanmode | 11 bytes |
  | 3B05  | SAM Accessories | thermostat/SAM | filter, UV, humidifier life % | 11 bytes |
  | 3B06  | SAM Dealer   | thermostat/SAM | dealer name, phone, config | 52 bytes |
  | 3B0E  | SAM Activity | thermostat->SAM | uint8 flag (observed: 0x01) | Thermostat writes to SAM as acknowledgment after receiving 3B03 notification |
  | 3E01  | HeatPump01 | some heatpumps | uint16 outside_temp_times16, coil_temp_times16, *more unknowns* |
  | 3E02  | HeatPump02 | heatpump, compressor | uint8 stage | shift right by 1 to get the stage number |

## SAM Register Space

The thermostat maintains a local cache of SAM data in its SAMINFO table (0x3B). The SAM maintains matching registers in its own AI PARMS table (0x3B). The two mirror each other.

### SAM-Served Registers (ABCD bus)

| Register | Size | Access | Description |
|----------|------|--------|-------------|
| 0104 | 120 bytes | r | Device identification (module name, firmware, model, serial) |
| 030D | 7 bytes | r | SAM status bytes |
| 3B02 | 29 bytes | rw | System state: temperatures, humidity, time, mode, occupancy |
| 3B03 | 150 bytes | rw | Zone settings: setpoints, fan modes, hold, zone names, override state |
| 3B04 | 11 bytes | rw | Vacation setting |
| 3B05 | 11 bytes | rw | Filter, UV, humidifier life percentage |
| 3B06 | 52 bytes | rw | Dealer info and configuration |
| 3B07-3B0D | 163 bytes each | rw | Schedules (non-Touch thermostats only): 7 1-day schedules each having 8 zones x 4 time periods x (start_time, heat_setpoint, cool_setpoint, fan option) |
| 3B0E | 1 byte | w | Activity acknowledgment (thermostat writes 0x01) |

### SAM->Thermostat Notification Mechanism

After accepting an ASCII zone command, the SAM actively **writes one of the registers 3B03-3B0D to the thermostat** on the ABCD bus. The thermostat acknowledges by writing 3B0E (value 0x01) back to the SAM. This is the primary change notification mechanism -- the thermostat does not discover changes through polling alone.

Registers that SAM writes settings into start with a 3-byte header containing flags that indicate which zones' and fields' data in the row are being written.  Other content in the write buffer is ignored and values for zones and fields not mentioned in the flags are left unchanged.  **We observe that the SAM does not always initialize field positions that will be ignored, instead leaving previous irrelevant buffer contents in place, which can look confusing.**

These same registers can be read from the thermostat; on read, the first header byte (zone bitmap) will be a mask showing which zones exist (i.e. which zone subfields in the response are meaningful); the next two bytes will be `00` and data from all fields and zones will be populated.  Fields for nonexistent zones are filled as appropriate, usually with `0`s.

Fields designated as a zone array are a sequence of 8 values with zone 1's first; a zone bitmap use a uint8 value where each bit represents one zone; zone 1 as `01` thru zone 8 as `80`.  One a single-zone system, only the zone 1 position will be used.

#### 3B02: System State

This row is used to read and write current state data; some fields (e.g. current temps and humidity) are read-only.

| Byte offset | Size | Field | Notes |
|-------------|------|-------|-------|
| 0 | 1 | Flag: zone bitmap | `00` on a one-zone system or for non-zoned field, or zone bitmap to select affected zones |
| 1 | 1 | metric_units | Display-unit flag common to every table-0x3B register (0=English/°F, 1=Metric/°C). Verified live 2026-06-26. The temperature, humidity, and setpoint fields in table-0x3B registers are encoded in this unit. (The field-write-flag scheme described for 3B03 does not apply here.) |
| 2 | 1 | reserved | 0x00 observed |
| 3-10 | 8 | Current temperature (8-zone int8 array) | Current temperature in the configured display unit, for each of 8 zones (read only) |
| 11-18 | 8 | Current humidity (8-zone int8 array) | Current humidity in %RH, for each of 8 zones (read only) - there is only one humidity sensor so all 8 values are always the same |
| 19 | 1 | TBD | Unknown |
| 20 | 1 | Outdoor temp | Outdoor air temperature in the configured display unit |
| 21 | 1 | Unoccupied zone flags (bitmap) | Positional bits indicate zones that have been set to Unoccupied (may only be settable on thermostat) |
| 22 | 1 | Mode | `00`=heat, `01`=cool, `02`=auto, `03`=electric, `04`=heatpump_only, `05`=off; upper bits also indicate heating/cooling and cool stage; flag `0010` |
| 23 | 1 | Display schedule period | Number of schedule period currently active on displayed zone (non-Touch only) |
| 24 | 1 | TBD | Unknown |
| 25 | 1 | Day of Week | Today's day (0=Sunday); flag=`0080` |
| 26-27 | 2 | Time of Day | Current time in minutes since 00:00; flag `0100` |
| 28 | 1 | Displayed Zone | Zone number currently shown on display; flag `0200` |

#### 3B03: Zone Settings

The SAM uses this row to get and set values that are different per zone on a zoned system.  Each field contains room for separate values for 8 zones; on a non-zoned system, only the first zone position is significant for each value.  Placeholder data fills all 8 possible zones' positions so the format is the same on any system regardless of zoning.  

(byte offsets within the 150-byte register):

| Byte offset | Size | Field | Notes |
|-------------|------|-------|-------|
| 0 | 1 | Flag: zone bitmap | `00` on a one-zone system, or zone bitmap to select affected zones |
| 1-2 | 2 | Flags: fields written | bit flags indicating which field(s) have been populated with values to write; bit positions listed below |
| 3-10 | 8 | Fan Mode (8-zone uint8 array) | Fan modes for 8 zones (`00`=auto, `01`=low, `02`=med, `03`=high); flag `0001` |
| 11 | 1 | Hold Flag (uint8 bitmap) | Positional bit set for any zone on permanent hold; flag `0002` |
| 12-19 | 8 | Heat Setpoint (int8 array) | Heat setpoint in degrees for 8 zones; flag `0004` |
| 20-27 | 8 | Cool Setpoint (int8 array) | Cool setpoint in degrees for 8 zones; flag `0008` |
| 28-35 | 8 | Target Humidity (int8 array) | Target humidity in %RH for 8 zones; all 8 zones set the same and only one target humidity actually; flag `0010` |
| 36 | 1 | Fan Auto Config | (TBD); flag `0020` |
| 37 | 1 | Timed Override Flag (bitmap) | positional bit set for any zone on timed override; flag `0040` (but may not be writable - TBD) |
| 38-53 | 16 | Override Time (uint16 array) | Override time remaining in minutes for 8 zones; flag `0080` but if nonzero, also written with either temp setpoint |
| 54-149 | 96 | Zone Name (12-byte string array) | 12-byte ascii string name for each of 8 zones; flag `0100` |

### SAM Polled Registers (from thermostat)

The SAM reads these registers from the thermostat. Those in the 3Cxx range always return exception 0x04 (register not served by thermostat) -- they may be SAM-internal registers.

| Register | Read Frequency | Notes |
|----------|---------------|-------|
| 3C14 | ~1/second | Most frequent, always exception |
| 3C0C | ~1/second | Always exception |
| 3C0D | ~1/second | Always exception |
| 3003 | ~8/hour | Always exception |
| 3005 | ~8/hour | Always exception |
| 3104 | ~4/hour | Always exception |
| 0420 | ~4/hour | Returns zeros (routine polling) |
| 0104 | ~4/hour | Device info |
| 0202 | ~1/minute | Time |

### 3B0E Acknowledgment Pattern

After SAM writes 3B03, the thermostat responds with 3B0E writes:
- **System commands** (BLIGHT, MODE): 3 x 3B0E, single burst, ~3s delay
- **Zone commands** (non-queued): ~11 x 3B0E, spread over ~8s in bursts of 3
- **Queued commands** (rapid succession): 20-50 x 3B0E, compressed burst

See the [SAM ASCII Protocol](SAM-ASCII-Protocol) page for detailed per-command protocol sequences.

## Register 061F Float Decode Analysis

**Theory:** 84-byte reply payload contains big-endian IEEE754 float32 values starting at byte offset 4.

**Evidence:**
- Only byte offset 4 produces plausible finite values across all positions
- Byte patterns are exact IEEE754: `41 23 33 33` = precisely 10.2, `41 63 33 33` = precisely 14.2
- 99.8% of frames decode cleanly as all-finite IEEE754
- Three floats drift slowly in lockstep (10.3->10.2->10.1->10.0), consistent with physical measurements

| Float offset | Stability | Value range | Distinct values | Guess |
|-------------|----------|------------|----------------|------|
| [0] (bytes 4-7) | Constant | 7.5 | 1 | Target superheat? |
| [1] (bytes 8-11) | Slow drift | 10.0-10.3 | 4 | Actual superheat? |
| [2] (bytes 12-15) | Slow drift | 14.0-14.3 | 4 | Subcooling? |
| [3] (bytes 16-19) | Slow drift | 12.0-12.3 | 4 | Second circuit measurement? |
| [4] (bytes 20-23) | Highly dynamic | -68 to +17 | 2230 | Live sensor / delta-T? |
| [5] (bytes 24-27) | Constant | 0.039 | 1 | Unknown constant |

**Note:** These values do NOT match outdoor ambient temperature. The best current guess is superheat/subcooling measurements from the variable-speed compressor refrigerant circuit. This needs verification against known compressor activity.

## Table / Row Addressing

The high byte of the register is the table number, and the low byte is the row in that table. Row 1 of every table contains the table definition:

```
Offset  Size  Field
0       2     Type (big-endian uint16)
2       8     Name (ASCII, null/space padded)
10      2     Total size in bytes (big-endian uint16)
12      1     Row count
13      2xN   Row definitions: N pairs of (size:u8, flags:u8)
```

Flags: bit 0 = readable, bit 1 = writable. `0x03` = read+write.

Example from table 0x02 (SYSTIME):

    0x0201 00 21 53 59 53 54 49 4d 45 20 00 19 03 13 01 03 03 03
    0x0202 0d 36 06
    0x0203 05 0c 0a

Starting after the register address at 0x0201:
* 0021 - type
* 53595354494d4520 = "SYSTIME " (ASCII)
* 00 19 = 25 bytes total size
* 03 = 3 rows
* 13 01 = row 1: 19 bytes, flags 01 (read-only)
* 03 03 = row 2: 3 bytes, flags 03 (read/write)
* 03 03 = row 3: 3 bytes, flags 03 (read/write)

## Table Listing by Device

Please add confirmed models to the right if it matches for your unit.

### Thermostat (0x20)

18 tables discovered on SYSTXCCITC01 (firmware CESR131493-14.02):

| Table | Name | Size | Rows | Key Contents |
|-------|------|------|------|-------------|
| 0x01 | DEVCONFG | 146 | 4 | Device config (row 4 = register 0104) |
| 0x02 | SYSTIME | 141 | 10 | System time, date, scheduling timers |
| 0x03 | INGUI | 79 | 10 | UI display settings |
| 0x04 | SSSBCAST | 97 | 32 | Broadcast data (row 32 = register 0420) |
| 0x06 | LINESET | 82 | 30 | Zone/line configuration |
| 0x2F | STARTUP | 407 | 13 | Startup/configuration data |
| 0x31 | INGDATA | 477 | 51 | Ingress data (large, many rows) |
| 0x3B | SAMINFO | 278 | 6 | SAM register cache (3B02-3B06, mirror of SAM) |
| 0x40 | SCHEDULE | 1,017 | 23 | Zone schedules, comfort profiles, vacation settings |
| 0x41 | TEMP | 102 | 2 | Temperature readings |
| 0x42 | LASTTEN | 221 | 4 | Last ten fault codes |
| 0x46 | MISC1 | 1,200 | 16 | WiFi config (row 8 = 4608), cloud server (row 9 = 4609) |
| 0x47 | RESTMR | 18 | 2 | Reset timers |
| 0x48 | HEALTH | 30 | 2 | Health/status monitoring |
| 0x49 | SYSCTRL | 853 | 11 | System control registers |
| 0x4A | MISC2 | 255 | 4 | Miscellaneous configuration |
| 0x4C | SYSMETRC | 322 | 3 | System metrics |
| 0x4E | CHARGING | 54 | 2 | Charging status |

Also confirmed on: SYSTXBBUID01-B, SYSTXCCITW01, SYSTXCCUIZ01-B

Additional tables from other thermostat models: 0x05 (EVEREST), 0x06 (LINESET), 0x30 (EECONFIG), 0x32 (LCD CTRL), 0x34 (4 ZONE), 0x39 (P MSCH), 0x3C (UI PARMS), 0x3D (DISPDATA), 0x3E (DCLEGACY), 0x3F (WSAM CCN)

### Zone Sensor (0x22)

| Table | Name | Confirmed Models |
|-------|------|-----------------|
| 0x01 | DEVCONFG | SYSTXCCSMS01 |
| 0x02 | SYSTIME | SYSTXCCSMS01 |
| 0x03 | RLCSMAIN | SYSTXCCSMS01 |
| 0x04 | SMT SNSR M | SYSTXCCSMS01 |
| 0x30 | EECONFIG | SYSTXCCSMS01 |
| 0x32 | SS SVCTL | SYSTXCCSMS01 |

### IndoorUnit / Furnace (0x40)

4 tables on 58CVA110 (CESR131516-24):

| Table | Name | Size | Rows | Confirmed Models |
|-------|------|------|------|-----------------|
| 0x01 | DEVCONFG | 188 | 6 | 355CAV / 58CVA110 / 58MVC100 |
| 0x02 | SYSTIME | 25 | 3 | 355CAV / 58CVA110 / 58MVC100 |
| 0x03 | RLCSMAIN | 498 | 30 | 355CAV / 58CVA110 / 58MVC100 |
| 0x04 | VARSPEED | 300 | 17 | 355CAV / 58CVA110 / 58MVC100 |

### Fan Coil (0x42)

| Table | Name | Confirmed Models |
|-------|------|-----------------|
| 0x01 | DEVCONFG | FE4ANF002 / FE4ANF003 |
| 0x02 | SYSTIME | FE4ANF003 |
| 0x03 | RLCSMAIN | FE4ANF002 / FE4ANF003 |
| 0x04 | VFANCOIL | FE4ANF002 / FE4ANF003 |

### OutdoorUnit (0x50)

| Table | Name | Confirmed Models |
|-------|------|-----------------|
| 0x01 | DEVCONFG | 264AN |
| 0x02 | SYSTIME | 264AN |
| 0x03 | RLCSMAIN | 264AN / 25HNB624A003 |
| 0x05 | TWOCACTY | 264AN / 25HNB624A003 |
| 0x3E | unknown | 264AN / 25HNB624A003 -- does not follow standard structure, contains coil temps and stage |

Note: Device 0x51 also observed with tables 0x01, 0x03, 0x06 (unknown names).

### OutdoorUnit2 / Variable-Speed Heat Pump (0x52)

4 tables on 24VNA948 (CESR131564-09):

| Table | Name | Size | Rows | Key Contents |
|-------|------|------|------|-------------|
| 0x01 | DEVCONFG | 188 | 6 | Device configuration |
| 0x02 | SYSTIME | 25 | 3 | System time |
| 0x03 | RLCSMAIN | 3,584 | 33 | Main relay/control data (many 222-byte write-only rows) |
| 0x06 | VAR COMP | 1,659 | 41 | Variable-speed compressor control |

### Zone Controller / Damper (0x60)

| Table | Name | Confirmed Models |
|-------|------|-----------------|
| 0x01 | DEVCONFG | SYSTXCC4ZC01 |
| 0x02 | SYSTIME | SYSTXCC4ZC01 |
| 0x03 | RLCSMAIN | SYSTXCC4ZC01 |
| 0x04 | 04ZONE STL | SYSTXCC4ZC01 |

Note: Device 0x61 also observed with tables 0x03, 0x34 (unknown names).

### SAM (0x92)

13 tables on SYSTXCCSAM01 (CESR131379-03). In normal installations the SAM is connected directly to the ABCD bus; bridge mode can be used to intercept frames between the bus and SAM for analysis.

| Table | Name | Size | Rows | Key Contents |
|-------|------|------|------|-------------|
| 0x01 | DEVCONFG | 188 | 6 | Device configuration (row 4 = device_info) |
| 0x02 | SYSTIME | 25 | 3 | System time |
| 0x03 | RLCSMAIN | 202 | 18 | Relay/control data |
| 0x04 | SAM INTF | 114 | 32 | SAM interface config (row 32 = register 0420) |
| 0x30 | EECONFIG | 1,597 | 86 | EEPROM configuration (many 16B rows) |
| 0x31 | SAM I/O | 32 | 4 | I/O control (row 4 is write-only) |
| 0x33 | RADIOTST | 410 | 9 | Radio test data |
| 0x39 | P MSCH | 927 | 9 | Program schedule (8 x 112B rows) |
| 0x3A | MEM R/W | 542 | 6 | Memory read/write (4 x 128B rows) |
| 0x3B | AI PARMS | 1,436 | 14 | SAM register data (3B02-3B0E, mirrors thermostat SAMINFO) |
| 0x3C | UI PARMS | 591 | 41 | UI parameters |
| 0x3D | DISPDATA | 75 | 3 | Display data |
| 0x3E | SAM 2CAP | 33 | 9 | SAM second capacity mode |

SAM AI PARMS table (0x3B) row map:

| Row | Size | Access | Register | Name |
|-----|------|--------|----------|------|
| 2 | 29 | rw | 3B02 | sam_state |
| 3 | 150 | rw | 3B03 | sam_zones |
| 4 | 11 | rw | 3B04 | sam_vacation |
| 5 | 11 | rw | 3B05 | sam_accessories |
| 6 | 52 | rw | 3B06 | sam_dealer |
| 7-13 | 163 | rw | 3B07-3B0D | Unknown |
| 14 | 1 | w | 3B0E | sam_activity (acknowledgment) |

### Other Devices

| Device | Table | Name | Notes |
|--------|-------|------|-------|
| 0x0E | unknown | unknown | NIM? |
| 0x80 | 0x34 | unknown | NIM? |
| 0xA0 | unknown | unknown | Training Tool |

## Polling Frequency

Relative read frequencies observed during a passive capture:

| Frequency | Registers |
|-----------|-----------|
| Continuous | SAM reads of 3C0C, 3C0D, 3C14, 3003, 3005 (all exception responses) |
| Frequent | 0302, 0303, 0306, 030A, 0604, 060E, 061F, 0104 |
| Regular | 030D, 0304, 030E, 0310, 0311, 0316, 0402, 0404, 0409, 040D, 0602, 060A, 0625 |
| Occasional | 0202 (time), 0203 (date) via broadcast |

## Endnotes
