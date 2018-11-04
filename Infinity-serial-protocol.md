Frames are variable length, as defined in the packet header.  Frames are terminated with a CRC16 checksum, using the header and data for the checksum calculation.

<table>
  <tr>
    <th colspan="12">Frame</th>
  </tr>
  <tr>
    <th colspan="8">Header</th>
    <th rowspan="2">Data</th>
    <th rowspan="2">Checksum</th>
  </tr>
  <tr>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
    <th>1 byte</th>
  </tr>
  <tr>
    <td>Dest Address</td>
    <td>Dest Bus</td>
    <td>Source Address</td>
    <td>Source Bus</td>
    <td>Length</td>
    <td>PID</td>
    <td>EXT</td>
    <td>Function</td>
    <th>0-255 bytes</th>
    <th>2 bytes</th>
  </tr>
</table>

It is possible that the source and destination addresses are only 1 byte, as it appears the second byte is always 0x01.  Also, the reserved bytes are unknown as to their function.  They always are 0x00.

    Dest: Destination Device of the packet
    Src:  Source Device of the packet (where the response will be sent)
    Length: Length in bytes of the data to follow
    Func: Function of the packet – read/write/etc (more detail to follow)
    Checksum: CRC16 checksum on entire frame

See [[Infinity - Known Devices]] for a list of devices.

Typical Function Codes:

    0x02 ACK02 -> "ACK02"
    0x06 ACK06 -> "ACK06"
         1 Byte Length, Data=0x00 – Seems to be an ACK to a write
         Variable Length > 3 bytes – a response to a read request
    0x0B READ_TABLE_BLOCK -> "READ"
         3 byte Length, Data=register of data to get
    0x0C WRITE_TABLE_BLOCK -> "WRITE"
         Variable Length > 3 bytes
         First 3 bytes of data are register to write
         Following bytes are data to write
    0x10 CHANGE_TABLE_NAME -> "CHGTBN"
    0x15 NACK -> "NACK"
         1 Byte Length, Data=0x0A
         Not sure of this – think it is an error response
    0x1E ALARM_PACKET -> "ALARM"
    0x22 READ_OBJECT_DATA -> "OBJRD"
    0x62 READ_VARIABLE -> "RDVAR"
    0x63 WRITE_VARIABLE -> "FORCE"
    0x64 AUTO_VARIABLE -> "AUTO"
    0x75 READ_LIST -> "LIST"

In observation, Device 0x2001 and 0x1F01 always initiates a 0x0B or 0x0C, and the response is always 0x06 or 0x15.  There is an instance of Device 0x4001 sending a 0x0B function to 0x4101, but it is unknown what this is for, as there is no response.

The 485 bus is a half duplex, multi-master network.  There seems to be nothing built into the protocol to prevent two devices from talking at the same time, with the exception that the stat (2001) does most of the requests, and other devices generally respond to that request.  Collisions are a possible and are a regular occurrence.  

A broadcast packet (which generally comes from 2001) just means that all devices should do something with it, but aside from that, all devices receive all data all the time on their transceivers and ignore packets not addressed to them (think of a half duplex ethernet hub).  There are only a two cases of broadcasts to the broadcast address so far: 3 requests from 1F01 (a touch stat) on startup, and date/time.  The Date/Time broadcast does happen on regular intervals.

