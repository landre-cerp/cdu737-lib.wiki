Welcome to the cdu737-lib wiki!

**NOTE THAT IT IS IN EARLY DEVELOPMENT STAGE AND SUBJECT TO BREAKING CHANGES**

This wiki explains how to communicate with the [Cockpit Master CS 737X CDU](https://www.cockpit-simulator.com/cs-737x-cdu/)

All these informations have been found watching at USB packets ([Wireshark capture USB](https://wiki.wireshark.org/CaptureSetup/USB)). No CDU was disassembled nor hurt during the process 🤣 
https://cockpit-master.com/index.php?id=3390

This CDU is only connected with USB cable. 

All this was tested on firmware 1.5.4  , 1.5.5

***


# Resources 

* [USB Developers official](https://www.usb.org/developers)
  * Hid usage table : https://www.usb.org/document-library/hid-usage-tables-14
* [Wireshark Capture USB](https://wiki.wireshark.org/CaptureSetup/USB)
* [USBPcap](https://desowin.org/usbpcap/)
* USB Complete: The Developer's Guide
* [HID Explorer](https://nondebug.github.io/webhid-explorer/)
* [USB Made simple](https://www.usbmadesimple.co.uk/index.html)
* [Reverse engineering a client USBdriver](https://lukeisadog.wordpress.com/2014/04/19/reverse-engineering-a-client-usb-driver-with-nodejs/)
* https://www.beyondlogic.org/usbnutshell/usb3.shtml#USBFunctions
* https://developer.chrome.com/articles/hid/#use

# Goal of this Library 

This will certainly remain a low level library, with some examples to display things and handle keypress.

***
# CS 737X CDU
## Display 💻 
The display is made of 14 lines of 24 columns. 
Available characters are limited to a certain "charset", and 8 colors. 

### VID & PID 
VID = 0x0483
PID = 0x5B36 by defaut ( pilot mode ) 
PID = 0x5B35 when in captain mode ( Menu + 8 ) 

The actual library does not work when in captain mode. 

### Colors

Those are the available colors 

- White = 0 
- CYAN = 1
- GREEN = 2
- PURPLE = 3
- YELLOW = 4
- RED = 9 
- BLUE = 10
- DARK_GREEN = 11

### Chars

You cannot display all the chars on the CDU. For example, there isno *.
The codes below are for "small" letters, which are still "caps" but smaller. 

```c#
  Space=0,  Lower = 0x01,  Greater = 0x02, Percent = 0x03, OpenParent = 0x04, CloseParent = 0x05, Dot = 0x06,
  Dash = 0x07, Slash = 0x08, Plus= 0x09, Colon = 0x0a, Semicolon = 0x0b, EmptySquare = 0x0c, UpArrow = 0x0d,
  DownArrow = 0xe, LeftArrow = 0x0f, RightArrow = 0x10, Degree =0x11, DegCelsius =0x12, DegFarenheit = 0x13,
  Check = 0x14, NeedInvertedBig01 = 0x15, NeedInvertedBig02 = 0x16,  NeedInvertedBig03 = 0x17, NeedInvertedBig04 = 0x18,
  NeedInvertedBig05 = 0x19, NeedInvertedBig06 = 0x1a, NeedInvertedBig07 = 0x1b,  Zero = 0x1c, One = 0x1d, Two = 0x1e,
  Three = 0x1f, Four =0x20, Five = 0x21, Six =0x22, Seven= 0x23, Eight = 0x24, Nine = 0x25, 
  A = 0x26, B =0x27, C =0x28, D = 0x29, E =0x2a, F =0x2b, G = 0x2c, H =0x2d, I =0x2e, J =0x2f, K =0x30,
  L = 0x31, M = 0x32, N= 0x33, O = 0x34, P = 0x35, Q = 0x36, R = 0x37, S = 0x38, T = 0x39, U = 0x3a,
  V = 0x3b, W = 0x3c, X = 0x3d, Y = 0x3e, Z = 0x3f,
```
You can combine "modifiers" to these char codes to obtain

```c#
- Big =  1<<6 // 64
- Inverted = 1 << 7 // 128 
```

Inverted means the char is "black" on "colored background"
If you want a "Big A inverted" the code is  0x26 ( A small caps ) | (1<<6) | (1<<7)

```
 0x      2    6
  A  : 0010 0110
| Big: 0100 0000 
| Inv: 1000 0000
----------------
       1110 0110
 0x      E   6
```

### LEDS 💡 

Leds are defined by one byte, each bit representing a LED. 
```c#
    // 0 all Off
    // 
    EXEC = 0b0000001, // EXEC on 1
    MSG  = 0b0000010, // MSG 2
    OFST = 0b0000100, // OFST 4
    FAIL = 0b0001000, // FAIL 8
    CALL = 0b0010000, // CALL 16
```
So if you want to light EXEC and MSG   

```c#
leds = 3 ;  // just binary "or" the constants 
```

### Brightness 🔆 
Screen and Keyboard brightness are defined by one byte each
The value goes from 0 to 0xFF ( dark to full brighness ) 

## Communication with the Device 🔗 

This is what HID Explorer shows
```yml
productName: Cockpit Simulator CDU
vendorId:    0x0483 (1155) STMicroelectronics
productId:   0x5B36 (23350)
opened:      true
collections[0]
  Usage: 0002:0001 (Simulation Controls > Flight Simulation Device)
  Input reports: 0x00
  Output reports: 0x00
Input report 0x00
  64 values * 8 bits (bits 0 to 511)
    Data,Var,Abs
    Usage: 0002:0000 (Simulation Controls usage 0x0000)
    Logical bounds: 0 to 0
    Physical bounds: 0 to 255
Output report 0x00
  64 values * 8 bits (bits 0 to 511)
    Data,Var,Abs
    Usage: 0002:0000 (Simulation Controls usage 0x0000)
    Logical bounds: 0 to 0
    Physical bounds: 0 to 255`
```
Complete information is made of 9 HIDReport of 64bytes. ( when you send hidReports, they are unNumbered. I first made a confusion between the hidReport number and the 1st byte of each hidReports which represent 1/8th of what's needed for the screen )

The 1st byte of each report is the "packet" number, from 1 to 9
The 63 next bytes represent information to display. ( 3 bytes for 2 chars and their color ). In each report you'll display 42 chars ( 63/3 * 2 )
If you send a hidReport with 1 as first byte , it'll fill the 1st line of the CDU and part of the 2nd line ( 42 - 24 = 18 chars )
The next report will start at char 19 of line 2 , etc.. 

Previously i thought you had to send the 8 64 buffers to display something but's it's wrong. You can send only 1 valid 64 bytes report with 1st byte between 1 and 8 to display something. 
If no report respecting this rule is received within a certain time , the display "times out" and fall back to the default cockpit master "wait screen" 

The 9nth HIDreport ( 64 bytes ) contains 3 significant bytes . Others are meaningless
You can send this report "alone" ( no need to send display one ) to update leds or brightness values when needed. 

- screen brightness  ( 0 to 0xff ) 
- keyboard brightness 
- led buffer . This is a byte where bits light led 

As said before, When the device stops receiving display reports ( 1st byte between 1 and 8) it goes back to "wait screen" 
This means that you have to "endless" loop and send things to the device. 

You cannot send data when only when something changes. 
If you send too much data , the device seems to "lag" ( not beeing able to process all as fast as you send them ) . 

I tried a finer update method only sending reports for updated lines, but it was not really a big improvement.

### Encode chars to fill the HIDreports.

CDU is 14x24 336 chars 
Reports are 8 * 64 512 bytes
How do we fill the reports to send correct chars and colors. 

2 chars are encoded and sent together in 3 bytes. 

```c#
 // Simply put two consecutive chars are encoded that way.
 // Assume they both are 0x47 0x47  (which is a dash '-')
 // red is 0x03 green is 0x02
 //  => [ 0x47 , 
 // 0x73 , (seven of the 0x47 second char)(col1=3) 
 // 0x24 ] (2=col2) 4(four of the 47 2nd char)
```
### How to read Key Press ⌨️ 

You need to read the HID Report, and each 1 / 0 defined a Key pressed or not. 

### Keys on the CDU 
In the HID report, key pressed starts at byte 2. 
Each bit of each byte describe if the key is pressed or not. 

I did not found the use of the 1st byte of the HID report. 

As you can see, if Byte2 = 0b10000000 it means that RSK1 is pressed ( Right Select Key 1 ) 
You can also see that some bits are not significat ( 1,0 of bytes 2 and 3 for example ) 

```c#
 
/*
 * Key mapping 
 * 
 Bx means byte X of the HID Input Report  ( 1st byte ?! ) 
 B2 is the 2nd Bye, mean xxxx[1] => Group 1

    bits  7    6        5    4    3       2    1         0
    ------------------------------------------------------
    B2  | RSK1 RSK2     RSK3 RSK4 RSK5    RSK6 *         *  
    B3  | LSK1 LSK2     LSK3 LSK4 LSK5    LSK6 *         *  
    B4  | *    INIT_REF RTE  CLB  DES     CRZ  BRT_MINUS BRT_PLUS
    B5  | *    *        MENU LEGS DEP_ARR HOLD PROG      EXEC
    B6  | *    N1       FIX  A    B       C    D         E 
    B7  | *    PREV     NEXT F    G       H    I         J
    B8  | 1    2        3    K    L       M    N         O
    B9  | 4    5        6    P    Q       R    S         T
    B10 | 7    8        9    U    V       W    X         Y
    B11 | .    0        ±    Z    sp      del  /         clr

*/
```
Unused buttons are always sending 1. ( * in the above table ) 

# Other Projects

This knowledge was used in my addition of CDU 737 support for the A10C and other Aircrafts of DCS, in [DCSFlightPanel](https://github.com/DCS-Skunkworks/DCSFlightpanels)
If you read the C# you can find implementation of these concepts and a small "abstraction" of CDU lines, color management, and displayed chars.