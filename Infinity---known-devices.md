This is a list of devices that are active on the bus, or were requested during initial startup. Items with questions marks are merely guesses.

### Addressing Scheme

Each device class uses a fixed high nibble with instance index (0-F) in the low nibble: `address = (class << 4) + index`. The thermostat temporarily moves to `0x1F` during bus discovery.

<table >
<tr><th>Type</th><th>Address</th><th>Description(s)</th><th>Verified Models</th></tr>
 <tr><td>Device Interfaces?</td><td>0E</td><td>NIM?</td><td>&nbsp;</td></tr>
 <tr><td>System Discovery</td><td>1F</td><td>Thermostat during bus initialization ("SystemInit")</td><td>Observed on SYSTXCCITC01</td></tr>
 <tr><td>User Interfaces</td><td>20</td><td>Master Thermostat</td><td>SYSTXBBUID01-B</td></tr>
 <tr><td>User Interfaces</td><td>20</td><td>Master Thermostat / Wifi Internet gateway</td><td>SYSTXCCITW01</td></tr>
 <tr><td>User Interfaces</td><td>20</td><td>Master Thermostat / Infinity Touch Control</td><td>SYSTXCCITC01-B (firmware CESR131493-14.02)</td></tr>
 <tr><td>User Interfaces</td><td>20</td><td>Master Thermostat / Infinity Zone Control / Zoning User Interface</td><td>SYSTXCCUIZ01-B</td></tr>
 <tr><td>User Interfaces</td><td>21</td><td>Zone 1 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>22</td><td>Zone 2 UI/SS / Infinity Smart Sensor for Infinity Zoning</td><td>SYSTXCCSMS01</td></tr>
 <tr><td>User Interfaces</td><td>23</td><td>Zone 3 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>24</td><td>Zone 4 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>25</td><td>Zone 5 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>26</td><td>Zone 6 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>27</td><td>Zone 7 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>User Interfaces</td><td>28</td><td>Zone 8 UI/SS</td><td>&nbsp;</td></tr>
 <tr><td>Remote Room Sensor</td><td>34</td><td>Infinity Smart Sensor</td><td>SYSTXCCSMS01-B</td></tr>
 <tr><td>Indoor Units</td><td>40</td><td>Variable Speed Furnace</td><td>Carrier 58CVA110 (CESR131516-24)</td></tr>
 <tr><td>Indoor Units</td><td>40</td><td>Furnace</td><td>Bryant 355CAV 3 Stage Heat, Var Fan / 58MVC100</td></tr>
 <tr><td>Indoor Units</td><td>41</td><td>Sub-unit ( IndoorUnit reads 030A from this address)</td><td>&nbsp;</td></tr>
 <tr><td>Indoor Units</td><td>42</td><td>Fan Coil</td><td>FE4ANF002 / FE4ANF003</td></tr>
 <tr><td>Outdoor Units</td><td>50</td><td>Heat Pump / AC (no register response on some models)</td><td>Bryant 264AN / 25HNB624A003</td></tr>
 <tr><td>Outdoor Units</td><td>51</td><td>Heat Pump / AC (tables 01, 03, 06 observed)</td><td>&nbsp;</td></tr>
 <tr><td>Outdoor Units</td><td>52</td><td>Variable Speed Heat Pump</td><td>Carrier 24VNA948 (CESR131564-09)</td></tr>
 <tr><td>Zone Devices</td><td>60</td><td>Infinity Zone Damper Control</td><td>SYSTXCC4ZC01</td></tr>
 <tr><td>Zone Devices</td><td>61</td><td>Damper Control</td><td>&nbsp;</td></tr>
 <tr><td>Unknown</td><td>65</td><td>Damper Control or Room Sensor</td><td>&nbsp;</td></tr>
 <tr><td>Network Interface Modules</td><td>80</td><td>NIM</td><td>SYSTXCCNIM01</td></tr>
 <tr><td>System Access Modules</td><td>92</td><td>SAM</td><td>SYSTXCCSAM01 (CESR131379-03)</td></tr>
 <tr><td>Unknown</td><td>96</td><td>Damper Control or Room Sensor</td><td>&nbsp;</td></tr>
 <tr><td>Training Tool</td><td>A0</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>Special</td><td>F1F1</td><td>Broadcast</td><td></td></tr>
</table>

### Sub-Unit Relationships

IndoorUnit (0x40) reads register 030A from IndoorUnit1 (0x41) at ~4.3 reads/minute. This is the only device-to-device communication not mediated by the thermostat. The 030A response is constant across all observations, suggesting static configuration.

### Bus Master Role

The thermostat (0x20) is the bus master and initiates nearly all polling. The SAM (0x92) is the only other device observed initiating reads/writes:
- SAM reads thermostat registers (3C14, 3C0C, 3C0D, 3003, 3005, 0104, 0420, 0202)
- SAM writes 3B03 (sam_zones) to the thermostat as change notification after processing ASCII commands
- Thermostat acknowledges with 3B0E writes back to SAM

See the [SAM ASCII Protocol](SAM-ASCII-Protocol) page for detailed bus behavior.


Equipment Still to Identify:
* Control User Interface (SYSTXCCUID01)
* Touch Control
* Infinity Remote Access Module
* Service Tool
* Comfort Zone Room Sensor (ZONECC0RRS01)- might be device ID96
