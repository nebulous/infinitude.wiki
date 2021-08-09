RS-485 is a half duplex, multi-master bus. Nothing prevents two devices from sending data at the same time. Collisions happen, and the framing protocol detects and responds to them.

Frames consist of an 8 byte header, variable length data, and finally a CRC16 checksum over the header and data.

All devices receive all data and ignore frames not addressed to them. When a device receives a frame with a valid checksum and its own address as destination, it responds with a positive acknowledgement (`ACK02` or `ACK06`) or a negative acknowledgement (`NAK`). The sending device resends the frame if it does not receive an acknowledgement, as a collision or other data corruption may have occurred.

The thermostat (address 2001) is usually the master, with other devices responding to its requests. The SAM (address 9201, if present) is sometimes the master, usually sending frames to the thermostat. The small number of masters means there are relatively few collisions.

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

In practice for home use, the bus byte is always 0x01 and PID/EXT bytes are always 0x00.

    Dest: Destination Device of the frame
    Src:  Source Device of the frame (where the response will be sent)
    Length: Length in bytes of the data, excluding header and checksum
    Func: Function of the packet – read/write/etc (see below)
    Checksum: CRC16 checksum over header and data

See [[Infinity - Known Devices]] for the addresses of known devices.

Typical function codes:

    0x02 ACK02 -> "ACK02"
    0x06 ACK06 -> "ACK06"
         1 byte length, Data=0x00 – seems to be an ACK to a write
         length > 3 bytes – a variable-length response to a read request
    0x0B READ_TABLE_BLOCK -> "READ"
         3 byte length, Data=register of data to get
    0x0C WRITE_TABLE_BLOCK -> "WRITE"
         length > 3 bytes
         First 3 bytes of data are register to write
         Following bytes are data to write
    0x15 NACK -> "NACK"
         1 byte length, Data=0x0A
         Negative acknowledgement -- no such table, table not writable, invalid data, function not supported

Other function codes:

    0x10 CHANGE_TABLE_NAME -> "CHGTBN"
    0x1E ALARM_PACKET -> "ALARM"
    0x22 READ_OBJECT_DATA -> "OBJRD"
    0x62 READ_VARIABLE -> "RDVAR"
    0x63 WRITE_VARIABLE -> "FORCE"
    0x64 AUTO_VARIABLE -> "AUTO"
    0x75 READ_LIST -> "LIST"

In observation, the thermostat (device 2001 or 1F01) always initiates a READ(0x0B) or WRITE(0x0C), and the response is always ACK06(0x06) or NAK(0x15).  There is an instance of Device 0x4001 sending a READ(0x0B) frame to 0x4101, but it is unknown what this is for, as there is no response.

A broadcast frame (destination address F1F1) generally comes from 2001 and means that all devices should do something with it. We have observed only two cases of broadcasts so far: three requests from 1F01 (a touch thermostat) at startup time, and a regular broadcast of date and time from the thermostat.