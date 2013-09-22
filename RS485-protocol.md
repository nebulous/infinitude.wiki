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
      <td>24v AC Common</td>
    </tr>
    <tr>
      <td>D</td>
      <td>Red</td>
      <td>24v AC Hot</td>
    </tr>
  </tbody>
</table>
  

[Discussion of the protocol is ongoing](http://cocoontech.com/forums/topic/11372-carrier-infinity/page-6)

Cheap ch341 based RS485 adapters like this one are known to work:

<a href="http://www.amazon.com/gp/product/B009SIDMNM/ref=as_li_ss_il?ie=UTF8&camp=1789&creative=390957&creativeASIN=B009SIDMNM&linkCode=as2&tag=sbhq-20"><img border="0" src="http://ws-na.amazon-adsystem.com/widgets/q?_encoding=UTF8&ASIN=B009SIDMNM&Format=_SL110_&ID=AsinImage&MarketPlace=US&ServiceVersion=20070822&WS=1&tag=sbhq-20" ></a><img src="http://ir-na.amazon-adsystem.com/e/ir?t=sbhq-20&l=as2&o=1&a=B009SIDMNM" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

Serial data is 38400 8N1 and is mostly the thermostat sending requests for data and the air handler/outdoor units replying with it.

[Sample Logs and simple parser](https://github.com/nebulous/infinitude/tree/master/sniff) - Please submit your own so we can compile a list of devices and registers.

The frame format is:

<table>
  <tr>
    <th colspan="7">Frame</th>
  </tr>
  <tr>
    <th colspan="5">Header</th>
    <th rowspan="2">Data</th>
    <th rowspan="2">Checksum</th>
  </tr>
  <tr>
    <th>2 bytes</th>
    <th>2 bytes</th>
    <th>1 byte</th>
    <th>2 bytes</th>
    <th>1 byte</th>
  </tr>
  <tr>
    <td>Dest Address</td>
    <td>Source Address</td>
    <td>Length</td>
    <td>Reserved</td>
    <td>Function</td>
    <th>0-255 bytes</th>
    <th>2 bytes</th>
  </tr>
</table>
