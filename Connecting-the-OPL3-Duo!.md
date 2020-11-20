The OPL3 Duo! can be used together with a lot of development platforms. Below you will find how to connect the board to your platform of choice.

The OPL3 Duo! works on either 5v or 3.3v. Make sure that the VCC voltage matches with the logic level voltage of your development board. For example 5v for Arduino and 3.3v for Teensy or Raspberry Pi.

<table>
<tr><th>Board type</th><th>A2<sup>1</sup></th><th>A1<sup>1</sup></th><th>A0<sup>1</sup></th><th>MOSI</th><th>SCK</th><th>/WR<sup>1</sup></th><th>/IC<sup>1</sup></th></tr>
<tr><td>Arduino</td><td>6</td><td>7</td><td>8</td><td>11 or ICSP4</td><td>13 or ICSP3</td><td>10</td><td>9</td></tr>
<tr><td>Teensy<sup>2</sup></td><td>6</td><td>7</td><td>8</td><td>11</td><td>13</td><td>10</td><td>9</td></tr>
<tr><td>Raspberry Pi / Orange Pi<sup>3</sup><td>22</td><td>18</td><td>16</td><td>19</td><td>23</td><td>15</td><td>13</td></tr>
<tr><td>NodeMCU<sup>4</sup></td><td></td><td></td><td></td><td>SD1</td><td>CLK</td><td></td><td></td></tr>
</table>

<sup>1</sup> Pins A2, A1, A0, /WR and /IC can be remapped to other digital IO pins when you initialize the library. Pin numbers shown here are library defaults.

<sup>2</sup> Teensy pinouts per board can be found at [https://www.pjrc.com/teensy/pinout.html](https://www.pjrc.com/teensy/pinout.html)

<sup>3</sup> On Raspberry Pi and Orange Pi the 3.3v and GND pins are located at pin 1 and 6 respectively of the GPIO header. You can also run ./connecting to get the pinout specifically for your Pi. By default SPI is disabled on most PIs. You can enable it in config by running sudo raspi-config and enabling SPI in the 'Interfacing Options' menu.

4 - On NodeMCU you need to manually configure the pins that are left blank in the table. For example you can use pins `D4` through `D8`.