In the `Config.h` file there are multiple definitions you can choose from to modify your simpleAC experience to fit your needs. Below is a exert of these and an explanation of what they do and why you may want them as well as any caveats that may come from using them.  
  
Each line can be uncommented by removing the `//`, this will enable the setting.
```c++
//-------Module Definitions- Delete the "//" of the modules you are using----------
//#define debug // Unmark this to enable output printing to the serial monitor, this will not continue without a open serial port.
//#define using_MP3 // Unmark this if using the df mp3player.
//#define using_RC522 // Unmark this if you are using the RC522 13.56MHz NFC-HF RFID reader.
#define using_PN532 // Unmark this if you are using the PN532 13.56MHz NFC-HF RFID reader.
#define using_LED // Unmark this if you want to enable the RGB LED.
#define using_Buzzer // Unmark this if you want to enable the Buzzer.
#define Sleep // Unmark this if you want to enable sleep mode (conserves battery).
```
## Explaination:
```c++
#define debug
```
This option will enable the simpleAC to print serial messages to a monitor on a PC. Only use while debugging.    
**NOTE:** if used in conjunction with sleep the simpleAC will have to be power cycled after awaking as windows can't handle the reconnection (may not be an issue on linux or mac).
<br/>
<br/>
```c++
#define using_MP3
```
This option will let the simpleAC know you have connected a [YX5300](https://www.ebay.co.uk/sch/i.html?_from=R40&_trksid=p2380057.m570.l1313&_nkw=YX5300) mp3 module and would like to use it to play back media when starting up, authorised access and unauthorised access. See [MP3 Player](https://github.com/clarketronics/SimpleAC/wiki/MP3-Players:) for more information.
<br/>
<br/>
```c++
#define using_RC522
```
Use this option when you have chosen to use a [RC522 ](https://www.ebay.co.uk/sch/i.html?_from=R40&_trksid=p2380057.m570.l1313&_nkw=rc522) or RC522 mini NFC reader. See [NFC Readers](https://github.com/clarketronics/SimpleAC/wiki/NFC-Readers:) page for more information
<br/>
<br/>
```c++
#define using_PN532
```
Use this option when you have chosen to use a [PN532](https://www.elechouse.com/elechouse/index.php?main_page=product_info&cPath=90_93&products_id=2276) NFC reader. See the [NFC Readers](https://github.com/clarketronics/SimpleAC/wiki/NFC-Readers:) page for more information
<br/>
<br/>
```c++
#define using_LED
```
This option will enable the onboard RGB led to provide feedback on what the device is doing. See [Outputs](https://github.com/clarketronics/SimpleAC/wiki/Output:) page for more information.
<br/>
<br/>
```c++
#define using_Buzzer
```
This option will enable the onboard buzzer to provide feedback on what the device is doing. See [Outputs](https://github.com/clarketronics/SimpleAC/wiki/Output:) page for more information.
<br/>
<br/>
```c++
#define Sleep
```
This line will enable sleep, the simpleAC will go to a low power state the current consumption depends on the current state when sleeping. See [Sleep](https://github.com/clarketronics/SimpleAC/wiki/Sleep:) page for more information.    
**NOTE:** if used in conjunction with debug the simpleAC will have to be power cycled after awaking as windows can't handle the reconnection (may not be an issue on linux or mac).

