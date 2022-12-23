Carrier's proprietary "ABCD" port is really just RS485 serial (ABC) and 24VAC (CD). 

<table>
  <thead>
    <tr>
      <th>Port</th>
      <th>Suggested Color</th>
      <th>Function</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>A</td>
      <td>Green</td>
      <td>RS-485 D+</td>
    </tr>
    <tr>
      <td>B</td>
      <td>Yellow</td>
      <td>RS-485 D-</td>
    </tr>
    <tr>
      <td>C</td>
      <td>White</td>
      <td>RS-485 Common and 24v AC Neutral</td>
    </tr>
    <tr>
      <td>D</td>
      <td>Red</td>
      <td>24v AC Hot</td>
    </tr>
  </tbody>
</table>

The RS-485 bus runs at 38400 bps 8N1.

Years ago [this thread](http://cocoontech.com/forums/topic/11372-carrier-infinity/page-6) hosted discussion of the protocol. People have moved on but you could try to restart discussion.

<table>
<tr>
  <td><a href="https://amzn.to/3jo8Hqg">DTECH USB RS-485 adapter with CP2102</a></td>
  <td>These adapters are cheap, in stock, and work seamlessly with Raspbian Buster (and probably many other devices).</td>
</tr>
<tr>
  <td><a href="https://amzn.to/3YKfU4d">Waveshare USB to RS232, RS485, & TTL with FTDI FT232RL</a></td>
  <td>Low cost industrial adapter and built off well supported FTDI FT232RL chipset.  Jumper on board to enable or disable 120ohm termination resistor.  Additional data available on <a href="https://www.waveshare.com/usb-to-rs232-485-ttl.htm">product website</a></td>
</tr>
<tr>
  <td><a href="https://amzn.to/3Ge7jzq">USR-TCP232-410s Ethernet RS-485 adapter</a></td>
  <td>These are more expensive and require setup, but they also work well and they don't require you to put a computer near your furnace. You can even use a PoE splitter to power it.</td>
</tr>
<tr>
  <td><a href="https://amzn.to/3jt8GBh">Waveshare Ethernet RS-485 adapter</a></td>
  <td>Lower cost version of above with similar features. Additional data available on <a href="https://www.waveshare.com/rs485-to-eth.htm">product website</a></td>
</tr>
<tr>
  <td><a href="https://www.amazon.com/gp/product/B009SIDMNM">CH340T USB adapter</a></td>
  <td>Cheap ch341/max485 based RS485 adapters like this one are known to work, but with limited reliability.</td>
</tr>
<tr>
  <td><a href="https://amzn.to/3BVsQKA">FTDI USB adapter</a></td>
  <td>This FTDI adaptor also works and has the advantage of a better-supported USB->serial chipset, a ground connection, removable terminal block, and easy-to-access intermediate TTL points</td>
</tr>
</table>

High quality RS-485 adapters will have three terminals, A(D+), B(D-), and Common/Ground. You should connect those to A, B, and C, respectively, on the ABCD bus. You should connect C to RS-485 Common/Ground -- it may work without it but don't risk it. You *must not* connect D to anything on your adapter.

According to [section 3 of TI's RS-485 Design Guide](https://www.ti.com/lit/an/slla272d/slla272d.pdf) RS-485 devices ideally should be connected in a single loop ("daisy chain") with no star or stub connections. Sometimes you can get by with a stub connection a foot or two long, but a stub may cause unreliable communication between all devices on the bus (not just your adapter). Some people have had issues if the wire gauge is not consistent across the entire system. Some people have had issues if the wires are not twisted (though because RS-485 is differential that should matter only for long runs in noisy environments).

The author has also gotten a cheap [MAX485-based rs485/ttl converter](https://amzn.to/2OAnRpl) working along with an [esp8266 board (nodemcu)](https://amzn.to/2KKANb7)to provide a wifi/telnet serial bridge to rs485 data. The esp8266 can also decode/encode frames in real time. Seen here lovingly mounted, hanging in mid-air, from its own wiring:
<a href="https://amzn.to/2KKANb7">![nodemcu and max485 module connected to infinitude](https://i.imgur.com/ZDndJEN.jpg?1)</a>

<a href="https://www.amazon.com/NodeMcu-Development-ESP8266-ESP-12F-Compatible/dp/B07M77H8HQ/ref=as_li_ss_il?keywords=wemos+d1&qid=1574438767&refinements=p_85:2470955011&rnid=2470954011&rps=1&sr=8-20&linkCode=li2&tag=sbec-20&linkId=d686ea6986f7b7ee1351ae40128752da&language=en_US" target="_blank"><img border="0" src="//ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B07M77H8HQ&Format=_SL160_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbec-20&language=en_US" ></a><img src="https://ir-na.amazon-adsystem.com/e/ir?t=sbec-20&language=en_US&l=li2&o=1&a=B07M77H8HQ" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

It's far simpler, safer, and only _slightly_ more expensive to use an [opto-isolated auto-sensing module](https://amzn.to/3BXZSdn) however.

Be aware that cheap RS485 adapters (especially older ones) may use RS232 lines to drive the transceiver mode.  If this is true, disconnecting the software on the PC may drive the RS485 chip to transmit mode and stop all communication on the bus.  If this happens an error will show on the thermostat, but will go away if you remove the RS485 adapter from the bus.

Miswiring can also cause the same fault. By disconnecting the adapter from the bus, the fault will be cleared.

Serial data is 38400 8N1 and is mostly the thermostat sending requests for data and the air handler/outdoor units replying with it.

Please **submit your own logs** and contribute to the list of devices and registers in this wiki.
