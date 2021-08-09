There are currently 2 types of reader that are supported both are available from various vendors and are generally considered hobbyist devices.

## Supported readers
* [PN532](https://github.com/clarketronics/SimpleAC/wiki/NFC-Readers:#pn532)
* [RC522](https://github.com/clarketronics/SimpleAC/wiki/NFC-Readers:#rc522)

## PN532
It is recommended if you plan on using the simpleAC with the implants (for example those sold by [Dangerous Things](https://dangerousthings.com/), [I Am Robot](https://chip-implants.com/) or [Digiwell](https://digiwell.com/)) that you purchase your PN532 from [Elechouse](https://www.elechouse.com/elechouse/index.php?main_page=product_info&cPath=90_93&products_id=2276) as these are of a known quality. Below are a couple images of PN532 modules to familiarise yourself with.

| Elechouse | Generic |
| --------- | -------- |
| <img src="https://www.elechouse.com/elechouse/images/product/NFCV4.jpg" width="250" height="250"> | <img src="https://m.media-amazon.com/images/I/61AvdmoimaL._AC_SX466_.jpg" width="250" height="250"> |

Which ever version of PN532 you choose to use it is important that you get one that has SPI functionality. You can tell that the PN532 has SPI by looking for pins labelled MISO, MOSI, SCLK and either SS or CS. If you have ordered a PN532 with little switches on them you will need to set the switches to SPI as shown on your PCB.

On the PN532 there is a power LED normally labelled PWR it is in the approximate centre of the PCB and is illuminated at all times when the reader is powered on. If you would like to use the least amount of power in sleep mode then it is advised that you remove this LED using a soldering iron.

## RC522
There are two primary variants of this reader, the full size or the mini. This reader will function identically to the PN532 however will generally have a harder time coupling with implants.

| Full size | Mini |
| --------- | -------- |
| <img src="http://www.haoyuelectronics.com/Attachment/MFRC-522/RC522_1.jpg" width="250" height="250"> | <img src="https://img.joomcdn.net/4450ab71c1d3c0b41c6cdf8f5dbaaaad8ae2da7a_original.jpeg" width="250" height="250"> |




