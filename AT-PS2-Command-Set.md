
The biggest difference between AT and XT keyboards is that the host can talk to the AT keyboard using bidirectional serial clock and data lines. 
Now that the host can talk to the keyboard; they used that to implement a short list of functions that was later expanded upon with PS/2 keyboards. 

This adapter aims to support several of this functions though not all. 
It is worth noting that some keyboard controllers do not support every function and instead just mimics a keyboard acknowledge signal without talking to the keyboard.  

Using this PDF as a reference: https://www.tayloredge.com/reference/Interface/atkeyboard.pdf
Here is a list of the command set commands and whether or not they are supported by this adapter


| Hex | Description| Implemented |
|--|--|--|
| 0xFF | **Reset** <br/>Causes keyboard to enter "Reset" mode. | :heavy_check_mark: |
| 0xFE  | **Resend**<br/>This is used to indicate an error in reception. Keyboard responds by resending the last scan code or command response sent to the host. However, 0xFE is never sent in response to a "Resend" command. | :x: |
| 0xFD | **Set Key Type Make** (PS/2 keyboards)<br/>Allows the host to specify a key that is to send only make codes. This key will not send break codes or typematic repeat. This key is specified by its set 3 scan code. | :x: |
| 0xFC | **Set Key Type Make/Break** (PS/2 keyboards)<br/>Similar to "Set Key Type Make", but both make codes and break codes are enabled (typematic is disabled.)  | :x: |
| 0xFB | **Set Key Type Typematic** (PS/2 keyboards)<br/>Similar to previous two commands, except make and typematic is enabled; break codes are disabled.  | :x: |
| 0xFA | **Set All Keys Typematic/Make/Break** (PS/2 keyboards)<br/>Default setting. Make codes, break codes, and typematic repeat enabled for all keys (except "Print Screen" key, which has no break code in sets 1 and 2.)  | :x: |
| 0xF9 | **Set All Keys Make** (PS/2 keyboards)<br/>Causes only make codes to be sent; break codes and typematic repeat are disabled for all keys.  | :x: |
| 0xF8 | **Set All Keys Make/Break** (PS/2 keyboards)<br/>Similar to previous two commands, except only typematic repeat is disabled.  | :x: |
| 0xF7 | **Set All Keys Typematic** (PS/2 keyboards)<br/>Similar to previous three commands, except only break codes are disabled. Make codes and typematic repeat are enabled.  | :heavy_check_mark: |
| 0xF6 | **Set Default** <br/>Load default typematic rate/delay (10.9cps / 500ms), key types (all keys typematic/make/break), and scan code set (2).  | :heavy_check_mark: |
| 0xF5 | **Disable** <br/>Keyboard stops scanning, loads default values (see "Set Default" command), and waits further instructions.  | :heavy_check_mark: |
| 0xF4 | **Enable** <br/>Re-enables keyboard after disabled using previous command.  | :heavy_check_mark: |
| 0xF3 | **Set Typematic Rate/Delay**<br/>Host follows this command with one argument byte that defines the typematic rate (CPS) and delay as follows: <br/>(Note: the PDF linked above has this table backwards which is incorrect) <table><thead> <tr> <th>Bits 0->4</th><th>CPS</th><th></th> <th>Bits 0->4</th><th>CPS</th><th></th> <th>Bits 0->4</th><th>CPS</th> </tr></thead> <tbody><tr><td>00000</td><td>30.0</td><td></td><td>01011</td><td>10.9</td><td></td><td>10110</td><td>4.3</td></tr><tr><td>00001</td><td>26.7</td><td></td><td>01100</td><td>10.0</td><td></td><td>10111</td><td>4.0</td></tr><tr><td>00010</td><td>24.0</td><td></td><td>01101</td><td>9.2</td><td></td><td>11000</td><td>3.7</td></tr><tr><td>00011</td><td>21.8</td><td></td><td>01110</td><td>8.6</td><td></td><td>11001</td><td>3.3</td></tr><tr><td>00100</td><td>20.0</td><td></td><td>01111</td><td>8.0</td><td></td><td>11010</td><td>3.0</td></tr><tr><td>00101</td><td>18.5</td><td></td><td>10000</td><td>7.5</td><td></td><td>11011</td><td>2.7</td></tr><tr><td>00110</td><td>17.1</td><td></td><td>10001</td><td>6.7</td><td></td><td>11100</td><td>2.5</td></tr><tr><td>00111</td><td>16.0</td><td></td><td>10010</td><td>6.0</td><td></td><td>11101</td><td>2.3</td></tr><tr><td>01000</td><td>15.0</td><td></td><td>10011</td><td>5.5</td><td></td><td>11110</td><td>2.1</td><td></td></tr><tr><td>01001</td><td>13.3</td><td></td><td>10100</td><td>5.0</td><td></td> <td>11111</td><td>2.0</td><td></td></tr><tr><td>01010</td><td>12.0</td><td></td><td>10101</td><td>4.6</td><td></td></tr></tbody></table><br/><table><thead> <tr> <th>Bits 5->6</th> <th>Delay (seconds)</th> </tr></thead> <tbody><tr> <td> 00b</td><td> 0.25</td></tr> <tr> <td> 01b</td><td> 0.50</td></tr> <tr> <td> 10b</td><td> 0.75</td></tr> <tr> <td> 11b</td><td> 1.00</td></tr> </tbody></table> | :heavy_check_mark: |
| 0xF2 | **Read ID** (PS/2 keyboards)<br/>The keyboard responds by sending a two-byte device ID of 0xAB, 0x83. | :heavy_check_mark: |
| 0xF0 | **Set Scan Code Set** (PS/2 keyboards)<br/>Host follows this command with one argument byte, that specifies which scan code set the keyboard should use. This argument byte may be 0x01, 0x02, or 0x03 to select scan code set 1, 2, or 3, respectively. You can get the current scan code set from the keyboard by sending this command with 0x00 as the argument byte. | :heavy_check_mark: |
| 0xEE | **Echo**<br/>The keyboard responds with "Echo" (0xEE).  |  :heavy_check_mark:  |
| 0xED | **Set/Reset LEDs**<br/>The host follows this command with one argument byte, that specifies the state of the keyboard's Num Lock, Caps Lock, and Scroll Lock LEDs. This argument byte is defined as follows: |  :heavy_check_mark:  |

