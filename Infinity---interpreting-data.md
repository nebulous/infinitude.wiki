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

The first row of the table usually describes the structure of the table, with the exception of a few tables.  The byte following the row length (the last three lines in the list above) may relate to 01=table structure, 02=ascii data, 03=binary data.