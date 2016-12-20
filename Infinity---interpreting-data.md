When data is read to or written from a device, it must have a way to address this data.  We refer to this entire address as a "register".  This nomenclature is taken from ModBUS, an industrial protocol.  It seems that this is always 3 bytes, and first byte is always 0x00.  Often times this first byte is ignored since we only assume is it part of the register address.

Entire registers are read or written at once.  Generally, the read and write requests only originate from the thermostat or possibly SAM (not verified)

After probing the registers in devices, there is a structure:

    0x0201 00 21 53 59 53 54 49 4d 45 20 00 19 03 13 01 03 03 03 03
    0x0202 0d 36 06               
    0x0203 05 0c 0a 

We have discovered that the high byte of the register relates to a table, and the low byte refers to a row in that table.  This is how to interpret the data from the 0x02 table above, starting after 0x0201:

* 0021 - unknown
* The next 8 bytes are the name of the table = 53595354494d4520 is SYSTIME with a trailing space (ascii)
* 00 19 relates to the size of the table (25 bytes) 
* 03 is the total number of rows in the table
* 13 is the bytes of this row (in hex) and 01 is unknown
* 03 is the bytes in the second row, and 03 is unknown
* 03 is the bytes in the third row, and 03 is unknown.

The first row of the table usually describes the structure of the table, with the exception of a few tables.  The byte following the row length (the last three lines in the list above) may be bit flags for register permissions (b0=read, b1=write).

This is a list of possible tables.  Please add confirmed models to the right if it matches for your unit.
<table>
<tr><th>Device</th><th>Table</th><th>Name</th><th>Confirmed Models</th></tr>
 <tr><td>0E</td><td>0x3E</td><td>??</td><td>&nbsp;</td></tr>
 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>20</td><td>0x01</td><td>DEVCONFG</td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x02</td><td>SYSTIME </td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x03</td><td>RLCSMAIN / INGUI</td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x04</td><td>DELUXEUI / SSSBCAST</td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x05</td><td>EVEREST </td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x06</td><td>LINESET</td><td>SYSTXCCITW01</td></tr>
 <tr><td>20</td><td>0x2F</td><td>STARTUP</td><td>SYSTXCCITW01</td></tr>
 <tr><td>20</td><td>0x30</td><td>EECONFIG</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x31</td><td>DUI DATA / INGDATA</td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x32</td><td>LCD CTRL</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x34</td><td>4 ZONE  </td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x39</td><td>P MSCH  </td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x3B</td><td>AI PARMS / NVMINIT</td><td>SYSTXBBUID01-B / SYSTXCCITW01 / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x3C</td><td>UI PARMS</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x3D</td><td>DISPDATA</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x3E</td><td>DCLEGACY</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>20</td><td>0x3F</td><td>WSAM CCN</td><td>SYSTXBBUID01-B / SYSTXCCUIZ01-B</td></tr>
 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>22</td><td>0x01</td><td>DEVCONFG</td><td> SYSTXCCSMS01 </td></tr>
 <tr><td>22</td><td>0x02</td><td>SYSTIME</td><td> SYSTXCCSMS01 </td></tr>
 <tr><td>22</td><td>0x03</td><td>RLCSMAIN</td><td> SYSTXCCSMS01 </td></tr>
 <tr><td>22</td><td>0x04</td><td>SMT SNSR M</td><td> SYSTXCCSMS01 </td></tr>
 <tr><td>22</td><td>0x30</td><td>EECONFIG</td><td> SYSTXCCSMS01 </td></tr>
 <tr><td>22</td><td>0x32</td><td>SS SVCTL</td><td> SYSTXCCSMS01 </td></tr>

 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>50</td><td>0x01</td><td>DEVCONFG</td><td>264AN</td></tr>
 <tr><td>50</td><td>0x02</td><td>SYSTIME </td><td>264AN</td></tr>
 <tr><td>50</td><td>0x03</td><td>RLCSMAIN</td><td>264AN / 25HNB624A003</td></tr>
 <tr><td>50</td><td>0x05</td><td>TWOCACTY</td><td>264AN / 25HNB624A003</td></tr>
 <tr><td>50</td><td>0x3E</td><td>unknown - does not follow structure
Coil temps and stage</td><td>264AN / 25HNB624A003</td></tr>
 <tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>51</td><td>0x01</td><td>??</td><td>&nbsp;</td></tr>
 <tr><td>51</td><td>0x03</td><td>??</td><td>&nbsp;</td></tr>
 <tr><td>51</td><td>0x06</td><td>??</td><td>&nbsp;</td>
 </tr><tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>40</td><td>0x01</td><td>DEVCONFG</td><td>355CAV / 58MVC100</td></tr>
 <tr><td>40</td><td>0x02</td><td>SYSTIME </td><td>355CAV / 58MVC100</td></tr>
 <tr><td>40</td><td>0x03</td><td>RLCSMAIN</td><td>355CAV / 58MVC100</td></tr>
 <tr><td>40</td><td>0x04</td><td>VARSPEED</td><td>355CAV / 58MVC100</td></tr>

 <tr><td>42</td><td>0x01</td><td>DEVCONFG</td><td> FE4ANF002 / FE4ANF003 </td></tr>
 <tr><td>42</td><td>0x02</td><td>SYSTIME</td><td> FE4ANF002 / FE4ANF003 </td></tr>
 <tr><td>42</td><td>0x03</td><td>RLCSMAIN</td><td> FE4ANF002 / FE4ANF003 </td></tr>
 <tr><td>42</td><td>0x04</td><td>VFANCOIL</td><td> FE4ANF002 / FE4ANF003 </td></tr>

 </tr><tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>60</td><td>0x01</td><td>DEVCONFG</td><td> SYSTXCC4ZC01 </td></tr>
 <tr><td>60</td><td>0x02</td><td>SYSTIME</td><td> SYSTXCC4ZC01 </td></tr>
 <tr><td>60</td><td>0x03</td><td>RLCSMAIN</td><td> SYSTXCC4ZC01 </td></tr>
 <tr><td>60</td><td>0x04</td><td>04ZONE STL</td><td> SYSTXCC4ZC01 </td></tr>

 </tr><tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>61</td><td>0x03</td><td>??</td><td>&nbsp;</td></tr>
 <tr><td>61</td><td>0x34</td><td>??</td><td>&nbsp;</td></tr>
 </tr><tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
 <tr><td>80</td><td>0x34</td><td>??</td><td>&nbsp;</td></tr>
</table>