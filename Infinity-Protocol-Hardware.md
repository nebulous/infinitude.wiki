Proprietary ABCD port is really just RS485 serial(AB) and 24VAC(CD). 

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

[Discussion of the protocol is ongoing - Join In!](http://cocoontech.com/forums/topic/11372-carrier-infinity/page-6)

<table>
<tr>
  <td><a href="http://www.amazon.com/gp/product/B009SIDMNM/ref=as_li_ss_il?ie=UTF8&camp=1789&creative=390957&creativeASIN=B009SIDMNM&linkCode=as2&tag=sbhq-20"><img border="0" src="http://ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B009SIDMNM&Format=_SL110_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbhq-20" ></a><img src="http://ir-na.amazon-adsystem.com/e/ir?t=sbhq-20&l=as2&o=1&a=B009SIDMNM" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" /></td>
  <td>Cheap ch341/max485 based RS485 adapters like this one are known to work</td>
</tr>
<tr><td></td><td></td></tr>
<tr>
  <td>
<a href="http://www.amazon.com/gp/product/B00MEBCE6Q/ref=as_li_tl?ie=UTF8&camp=1789&creative=390957&creativeASIN=B00MEBCE6Q&linkCode=as2&tag=sbhq-20&linkId=QG2KXC5HIOPXEGEB"><img border="0" src="http://ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B00MEBCE6Q&Format=_SL110_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbec-20" ></a><img src="http://ir-na.amazon-adsystem.com/e/ir?t=sbec-20&l=as2&o=1&a=B00MEBCE6Q" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />
  </td>
  <td>This FTDI adaptor also works and has the advantage of a ground connection, removable terminal block, and easy-to-access intermediate TTL points</td>
</tr>
</table>


The author has also gotten a cheap [MAX485-based rs485/ttl converter](https://amzn.to/2OAnRpl) working along with an [esp8266 board (nodemcu)](https://amzn.to/2KKANb7)to provide a wifi/tenet serial bridge to rs485 data. The esp8266 can also decode/encode frames in real time. Seen here lovingly mounted, hanging in mid-air, from its own wiring:
<a href="https://amzn.to/2KKANb7">![nodemcu and max485 module connected to infinitude](https://i.imgur.com/ZDndJEN.jpg?1)</a>

<a href="https://www.amazon.com/NodeMcu-Development-ESP8266-ESP-12F-Compatible/dp/B07M77H8HQ/ref=as_li_ss_il?keywords=wemos+d1&qid=1574438767&refinements=p_85:2470955011&rnid=2470954011&rps=1&sr=8-20&linkCode=li2&tag=sbec-20&linkId=d686ea6986f7b7ee1351ae40128752da&language=en_US" target="_blank"><img border="0" src="//ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B07M77H8HQ&Format=_SL160_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbec-20&language=en_US" ></a><img src="https://ir-na.amazon-adsystem.com/e/ir?t=sbec-20&language=en_US&l=li2&o=1&a=B07M77H8HQ" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

Be aware that cheap RS485 adapters may use RS232 lines to drive the transceiver mode.  If this is true, disconnecting the software on the PC may drive the RS485 chip to transmit mode and stop all communication on the bus.  If this happens an error will show on the thermostat, but will go away if you remove the RS485 adapter from the bus.

Miswiring can also cause the same fault. By disconnecting the adapter from the bus, the fault will be cleared.

According to [section 3 of TI's RS-485 Design Guide](https://www.ti.com/lit/an/slla272d/slla272d.pdf) RS-485 devices should be connected in a single loop ("daisy chain") with no star or stub connections. Sometimes you can get by with a stub connection a few inches long, but a stub may cause unreliable communication between all devices on the bus (not just your adapter). Some people have had issues if the wire gauge is not consistent across the entire system. Some people have had issues if the wires are not twisted (though because RS-485 is differential that should matter only for long runs in noisy environments).

High quality RS-485 adapters will have three terminals, A(D+), B(D-), and Common/Ground. You should connect those to A, B, and C, respectively, on the ABCD bus. You *should* connect C to RS-485 Common/Ground. You *must not* connect D to anything on your adapter.

Serial data is 38400 8N1 and is mostly the thermostat sending requests for data and the air handler/outdoor units replying with it.

Please **submit your own logs** and contribute to the list of devices and registers in this wiki.
