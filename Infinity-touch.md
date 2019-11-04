SOC used is a SuperH (SH2A) architecture either 7267 or 7269 running at 144 or 266Mhz
http://www.renesas.com/products/mpumcu/superh/sh7260

WiFi module is a MICROCHIP - MRF24WB0MA (<a href="http://ww1.microchip.com/downloads/en/DeviceDoc/70632C.pdf">datasheet</a>)

The back side of the board contains a 16Mbyte FLASH in a TSOP package.
(<a href="http://www.findic.us/s29gl128s90tfi020-datasheet-pdf-en-MmQGgwJQp.html">datasheet</a>)

<a href="http://www.amazon.com/gp/product/B005T8M3U8/ref=as_li_ss_il?ie=UTF8&camp=1789&creative=390957&creativeASIN=B005T8M3U8&linkCode=as2&tag=sbhq-20">
  <img src="http://ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B005T8M3U8&Format=_SL160_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbhq-20" >
</a>

SYSTXCCITC01-B CPU is upgraded from the SH7267 to an SH7269. Comm chip is replaced with a WiLink 8 CC1835. The equivalent Bryant part number is SYSTXBBECC01-B.

SYSTXCCITC01 firmware 131493-12 can be downloaded from here: http://cacbdpapps.net/marketing/eula/Infinity_Touch_V12_h-eula.html
The latest "A" version, 131493-14.01, along with the latest B version 131626-01.30 are here: http://cacbdpapps.net/marketing/eula/Infinity_Touch_V1401-0130_h-eula.html

The firmware files are Intel hex encoded. But none of the ihex to bin file converters worked on them, despite being perfectly valid ihex files, so @Zhentar wrote one to address endianness issues: https://github.com/Zhentar/ihex_to_bin/ (batteries not included - uses hardcoded file paths 😅)

131493-12 has a ~1.3MB code section, so it's definitely not running anything easy to work with like a linux kernel; I haven't come across any strings identifying a standard OS yet (the MRF24WB0MA on the other hand may be running MQX RTOS).

U10 on the back (screen side) of the board appears to be a <a href="https://www.maximintegrated.com/en/products/interface/transceivers/MAX3443E.html">MAX3443</a> surrounded by the expected resistor bridges and capacitors for that circuit block.


It appears to handle encryption on board and have a SPI bus interface, so as a last resort sniffing the SPI traffic could work. Fortunately that hasn't proved necessary.

It has a 14 pin H-UDI debug connector as well as at least one debug (ttl?) serial port broken out. 

The serial port appears to be unconnected. Power cycled with logic probes attached to soldered headers shows that the RX pin goes lower after boot, but the TX pin appears to be NC.

All control apps seem to be based on Adobe AIR. What OS does it use? Can it be rooted? Can the USB port be used for anything other than loading background images? Any ideas or knowledge welcome.

<a href="http://i.imgur.com/WNI1pYC.jpg"><img src="http://i.imgur.com/WNI1pYC.jpg" title="Front panel" /></a>
<a href="http://imgur.com/HoHzQqA"><img src="http://i.imgur.com/HoHzQqA.jpg" title="Main board" alt="" /></a>
<a href="http://imgur.com/a/bkcHX#6"><img src="http://i.imgur.com/lMTA9oK.jpg" title="board back" /></a>
<a href="http://imgur.com/a/bkcHX#7"><img src="http://i.imgur.com/PN61NVI.jpg" title="board front" /></a>
