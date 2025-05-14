
<html>
<body>
<!--StartFragment--><h1>ESP8266 WiFi Module Integration with TEC-1 using MINT</h1>
<p><img src="https://user-images.githubusercontent.com/58069246/170593318-4a198b77-e727-49a6-97fe-220a10a38ed1.png" alt="ESP8266 Module"></p>
<h2>Introduction</h2>
<p>The ESP8266 is a low-cost Wi-Fi microchip with full TCP/IP stack and microcontroller capability produced by Espressif Systems. This document details how to integrate the ESP8266 with the TEC-1 computer using MINT (Minimalist INTerpreter), allowing your TEC-1 to connect to WiFi networks and the internet.</p>
<h2>Hardware Overview</h2>
<p>The ESP8266 provides the TEC-1 with:</p>
<ul>
<li>802.11 b/g/n WiFi connectivity</li>
<li>TCP/IP stack</li>
<li>UART interface for communication with the TEC-1</li>
<li>Up to 17 GPIO pins (depending on model)</li>
<li>Operating voltage: 3.3V (important: level shifting may be required)</li>
</ul>
<p><img src="https://user-images.githubusercontent.com/58069246/170593374-e48582d4-5d61-4f62-bd24-7362dcd355b2.png" alt="ESP8266 Pinout"></p>
<h2>Connection to TEC-1</h2>
<p>To connect the ESP8266 to the TEC-1:</p>
<ol>
<li>Connect the ESP8266's RX to the TEC-1's TX (with appropriate level shifting if needed)</li>
<li>Connect the ESP8266's TX to the TEC-1's RX (with appropriate level shifting if needed)</li>
<li>Connect VCC to 3.3V</li>
<li>Connect GND to ground</li>
<li>Connect CH_PD (chip enable) to 3.3V</li>
</ol>
<p><strong>Important</strong>: The ESP8266 operates at 3.3V. The TEC-1 typically operates at 5V logic levels. Use appropriate level shifters to convert between these voltage levels to avoid damaging the ESP8266.</p>
<h2>Communication with ESP8266</h2>
<p>The TEC-1 communicates with the ESP8266 via serial UART at 4800 baud. The ESP8266 default baud rate is typically 115200, so it needs to be changed to match the TEC-1's capabilities.</p>
<h3>Setting ESP8266 Baud Rate to 4800</h3>
<p>Before using with the TEC-1, configure the ESP8266 to use 4800 baud:</p>
<ol>
<li>Connect the ESP8266 to a computer using a USB-to-serial adapter</li>
<li>Using a terminal program, connect at the default baud rate (typically 115200)</li>
<li>Send the command: <code>AT+UART_DEF=4800,8,1,0,0</code></li>
<li>The ESP8266 should respond with "OK"</li>
<li>Disconnect and reconnect at 4800 baud to verify the change</li>
</ol>
<h2>AT Command Set for ESP8266</h2>
<p>The ESP8266 is controlled using AT commands sent over the serial connection. Here are essential commands:</p>

Command | Description | Example
-- | -- | --
AT | Test the connection | AT
AT+RST | Reset the ESP8266 | AT+RST
AT+GMR | Show firmware version | AT+GMR
AT+CWMODE=<mode> | Set WiFi mode (1=station, 2=AP, 3=both) | AT+CWMODE=1
AT+CWJAP=<ssid>,<pwd> | Connect to WiFi network | AT+CWJAP="MyNetwork","password123"
AT+CWLAP | List available WiFi networks | AT+CWLAP
AT+CIPSTART=<type>,<addr>,<port> | Start TCP/UDP connection | AT+CIPSTART="TCP","192.168.1.100",80
AT+CIPSEND=<len> | Send data (followed by the data) | AT+CIPSEND=16
AT+CIPCLOSE | Close connection | AT+CIPCLOSE


<h2>MINT WiFi Scanner Implementation</h2>
<p>Below is a MINT implementation of a WiFi scanner for the TEC-1 that communicates with the ESP8266 to scan and display available WiFi networks:</p>
<pre><code>// WiFi Network Scanner in MINT language
// Variables:
// a = baud rate
// n = number of networks found
// i = loop counter
// s = signal strength (RSSI)
// e = encryption type
// t = temporary storage

:A 4800 a! 1 w! 0 d! 100(); // Setup: baud rate, WiFi mode, disconnect, delay
:B `scan start`/N s() n! n 0 = (`no networks found`/N) /E (`networks found`/N n./N 0i! /U(i n &lt; /W i 1+ " . `: ` i g() ` (` i r() ` )` i e() 0 = (32/C) /E (`*`) /N 10() i 1+i! )) `scan done`/N 5000() ;
:C A /U(B) ;

// Initialize and run
C
</code></pre>
<h3>Code Explanation</h3>
<h4>Function A (Setup)</h4>
<pre><code>:A 4800 a! 1 w! 0 d! 100(); 
</code></pre>
<ul>
<li>Sets baud rate to 4800 (<code>4800 a!</code>)</li>
<li>Sets WiFi mode to station mode (<code>1 w!</code>)</li>
<li>Disconnects from any network (<code>0 d!</code>)</li>
<li>Delays for 100ms (<code>100()</code>)</li>
</ul>
<h4>Function B (Scan)</h4>
<pre><code>:B `scan start`/N s() n! n 0 = (`no networks found`/N) /E (`networks found`/N n./N 0i! /U(i n &lt; /W i 1+ " . `: ` i g() ` (` i r() ` )` i e() 0 = (32/C) /E (`*`) /N 10() i 1+i! )) `scan done`/N 5000() ;
</code></pre>
<ul>
<li>Prints "scan start" with newline (<code>/N</code>)</li>
<li>Calls scan function and stores result in n (<code>s() n!</code>)</li>
<li>If no networks found (<code>n 0 =</code>), prints "no networks found"</li>
<li>If networks found:
<ul>
<li>Prints count and information for each network</li>
<li>For each network:
<ul>
<li>Prints index, name, signal strength</li>
<li>Prints asterisk if encrypted</li>
</ul>
</li>
<li>Waits 5000ms between scans</li>
</ul>
</li>
</ul>
<h4>Function C (Main)</h4>
<pre><code>:C A /U(B) ;
</code></pre>
<ul>
<li>Calls setup function A</li>
<li>Runs scan function B in an infinite loop</li>
</ul>
<h3>Helper Functions</h3>
<p>The code assumes the existence of these helper functions that would need to be implemented to interface with the ESP8266:</p>
<ul>
<li><code>s()</code> - Sends AT+CWLAP command and returns number of networks found</li>
<li><code>g()</code> - Gets SSID of network at index i</li>
<li><code>r()</code> - Gets RSSI of network at index i</li>
<li><code>e()</code> - Gets encryption type of network at index i (returns 0 if encrypted)</li>
</ul>
<h2>Internet Connectivity with ESP8266</h2>
<h3>Establishing a TCP Connection</h3>
<p>To establish a TCP connection using MINT and the ESP8266, you can use this code pattern:</p>
<pre><code>// TCP client implementation
// Variables:
// a = target IP octet 1
// b = target IP octet 2
// c = target IP octet 3
// d = target IP octet 4
// p = port number
// s = status

:T a.`.`b.`.`c.`.`d t! p p! `AT+CIPSTART="TCP","`t`,`p /N 1000() s!; // Start TCP connection
:S n! `AT+CIPSEND=`n /N ; // Prepare to send n bytes
:C `AT+CIPCLOSE` /N ; // Close connection
</code></pre>
<h3>Example: Sending HTTP Request</h3>
<p>This example sends a simple HTTP GET request to a web server:</p>
<pre><code>// HTTP GET request example
// Set server IP and port
192 a! 168 b! 1 c! 100 d! 80 p!
// Start TCP connection
T
// Send HTTP request
47 S // Length of request
`GET / HTTP/1.1
Host: 192.168.1.100

` // Data to send
// Close connection after receiving response
C
</code></pre>
<h2>Troubleshooting</h2>
<p>Common issues when working with the ESP8266:</p>
<ol>
<li>
<p><strong>No response to AT commands</strong></p>
<ul>
<li>Verify power connections (3.3V and GND)</li>
<li>Ensure CH_PD (chip enable) is connected to 3.3V</li>
<li>Check that TX/RX connections are correct and properly level-shifted</li>
<li>Verify baud rate settings match</li>
</ul>
</li>
<li>
<p><strong>Cannot connect to WiFi network</strong></p>
<ul>
<li>Verify network SSID and password</li>
<li>Ensure network is within range</li>
<li>Check if network supports the security type used by ESP8266</li>
</ul>
</li>
<li>
<p><strong>Connection unstable or drops</strong></p>
<ul>
<li>Check power supply (ESP8266 can require up to 300mA during transmission)</li>
<li>Improve antenna positioning or add an external antenna</li>
<li>Reduce distance to access point</li>
</ul>
</li>
</ol>
<h2>References</h2>
<ol>
<li><a href="https://www.espressif.com/en/products/socs/esp8266">ESP8266 Datasheet and Documentation</a></li>
<li><a href="https://github.com/SteveJustin1963/tec-MINT">TEC-1 Computer Documentation</a></li>
<li><a href="https://cdn.sparkfun.com/datasheets/Wireless/WiFi/Command%20Doc.pdf">ESP8266 AT Command Reference</a></li>
<li><a href="https://www.exploreembedded.com/wiki/Arduino_Support_for_ESP8266_with_simple_test_code">Arduino Support for ESP8266</a></li>
<li><a href="https://github.com/SteveJustin1963/tec-TCPIP">TEC-1 TCP/IP Stack GitHub Repository</a></li>
</ol><!--EndFragment-->
</body>
</html>

 
### References

1. [PPP HOWTO – TLDP](https://tldp.org/HOWTO/PPP-HOWTO/)
2. [Z80 TCP/IP on KC85](http://kc85.info/index.php/kcnet-75/z80-tcpip-159.html?showall=)
3. [WiFi Module ESP8266 – RobotGear](https://www.robotgear.com.au/Product.aspx/Details/1028-WiFi-Module-ESP8266-SOC-with-802-11-b-g-n-and-TCP-IP)
4. [ESP8266 – NURDspace](https://nurdspace.nl/ESP8266)
5. [Using the ESP8266 Module – Instructables](https://www.instructables.com/Using-the-ESP8266-module/)
6. [ESP8266 Community Forum](http://www.esp8266.com/)
7. [ESP8266 Command Reference – SparkFun PDF](https://cdn.sparkfun.com/datasheets/Wireless/WiFi/Command%20Doc.pdf)
8. [ESP8266 Wiki – GitHub](https://github.com/esp8266/esp8266-wiki/wiki)
9. [GCC Xtensa – GitHub](https://github.com/jcmvbkbc/gcc-xtensa)
10. [Arduino Support for ESP8266 – Explore Embedded](https://www.exploreembedded.com/wiki/Arduino_Support_for_ESP8266_with_simple_test_code)
11. [ESP8266 – Wikipedia](https://en.wikipedia.org/wiki/ESP8266)
12. [ForthNet – Taygeta](https://www.taygeta.com/networking/forthnet.html)
13. [PowerNet – MPE Forth](https://www.mpeforth.com/powernet.htm)
14. [LwIP – Wikipedia](https://en.wikipedia.org/wiki/LwIP)
15. [CamelForth TCP/IP on Z88 – World of Spectrum](http://www.worldofspectrum.org/z88forever/camelforth/camel-tcpip.html)

 
# ESP8266 WiFi Module Integration with TEC-1 using MINT

![ESP8266 Module](https://user-images.githubusercontent.com/58069246/170593318-4a198b77-e727-49a6-97fe-220a10a38ed1.png)

## Introduction

The ESP8266 is a low-cost Wi-Fi microchip with full TCP/IP stack and microcontroller capability produced by Espressif Systems. This document details how to integrate the ESP8266 with the TEC-1 computer using MINT (Minimalist INTerpreter), allowing your TEC-1 to connect to WiFi networks and the internet.

## Hardware Overview

The ESP8266 provides the TEC-1 with:
- 802.11 b/g/n WiFi connectivity
- TCP/IP stack
- UART interface for communication with the TEC-1
- Up to 17 GPIO pins (depending on model)
- Operating voltage: 3.3V (important: level shifting may be required)

![ESP8266 Pinout](https://user-images.githubusercontent.com/58069246/170593374-e48582d4-5d61-4f62-bd24-7362dcd355b2.png)

## Connection to TEC-1

To connect the ESP8266 to the TEC-1:

1. Connect the ESP8266's RX to the TEC-1's TX (with appropriate level shifting if needed)
2. Connect the ESP8266's TX to the TEC-1's RX (with appropriate level shifting if needed)
3. Connect VCC to 3.3V
4. Connect GND to ground
5. Connect CH_PD (chip enable) to 3.3V

**Important**: The ESP8266 operates at 3.3V. The TEC-1 typically operates at 5V logic levels. Use appropriate level shifters to convert between these voltage levels to avoid damaging the ESP8266.

## Communication with ESP8266

The TEC-1 communicates with the ESP8266 via serial UART at 4800 baud. The ESP8266 default baud rate is typically 115200, so it needs to be changed to match the TEC-1's capabilities.

### Setting ESP8266 Baud Rate to 4800

Before using with the TEC-1, configure the ESP8266 to use 4800 baud:

1. Connect the ESP8266 to a computer using a USB-to-serial adapter
2. Using a terminal program, connect at the default baud rate (typically 115200)
3. Send the command: `AT+UART_DEF=4800,8,1,0,0`
4. The ESP8266 should respond with "OK"
5. Disconnect and reconnect at 4800 baud to verify the change

## AT Command Set for ESP8266

The ESP8266 is controlled using AT commands sent over the serial connection. Here are essential commands:

| Command | Description | Example |
|---------|-------------|---------|
| AT | Test the connection | AT |
| AT+RST | Reset the ESP8266 | AT+RST |
| AT+GMR | Show firmware version | AT+GMR |
| AT+CWMODE=\<mode> | Set WiFi mode (1=station, 2=AP, 3=both) | AT+CWMODE=1 |
| AT+CWJAP=\<ssid>,\<pwd> | Connect to WiFi network | AT+CWJAP="MyNetwork","password123" |
| AT+CWLAP | List available WiFi networks | AT+CWLAP |
| AT+CIPSTART=\<type>,\<addr>,\<port> | Start TCP/UDP connection | AT+CIPSTART="TCP","192.168.1.100",80 |
| AT+CIPSEND=\<len> | Send data (followed by the data) | AT+CIPSEND=16 |
| AT+CIPCLOSE | Close connection | AT+CIPCLOSE |

## MINT WiFi Scanner Implementation

Below is a MINT implementation of a WiFi scanner for the TEC-1 that communicates with the ESP8266 to scan and display available WiFi networks:

```
// WiFi Network Scanner in MINT language
// Variables:
// a = baud rate
// n = number of networks found
// i = loop counter
// s = signal strength (RSSI)
// e = encryption type
// t = temporary storage

:A 4800 a! 1 w! 0 d! 100(); // Setup: baud rate, WiFi mode, disconnect, delay
:B `scan start`/N s() n! n 0 = (`no networks found`/N) /E (`networks found`/N n./N 0i! /U(i n < /W i 1+ " . `: ` i g() ` (` i r() ` )` i e() 0 = (32/C) /E (`*`) /N 10() i 1+i! )) `scan done`/N 5000() ;
:C A /U(B) ;

// Initialize and run
C
```

### Code Explanation

#### Function A (Setup)
```
:A 4800 a! 1 w! 0 d! 100(); 
```
- Sets baud rate to 4800 (`4800 a!`)
- Sets WiFi mode to station mode (`1 w!`)
- Disconnects from any network (`0 d!`)
- Delays for 100ms (`100()`)

#### Function B (Scan)
```
:B `scan start`/N s() n! n 0 = (`no networks found`/N) /E (`networks found`/N n./N 0i! /U(i n < /W i 1+ " . `: ` i g() ` (` i r() ` )` i e() 0 = (32/C) /E (`*`) /N 10() i 1+i! )) `scan done`/N 5000() ;
```
- Prints "scan start" with newline (`/N`)
- Calls scan function and stores result in n (`s() n!`)
- If no networks found (`n 0 =`), prints "no networks found"
- If networks found:
  - Prints count and information for each network
  - For each network:
    - Prints index, name, signal strength
    - Prints asterisk if encrypted
  - Waits 5000ms between scans

#### Function C (Main)
```
:C A /U(B) ;
```
- Calls setup function A
- Runs scan function B in an infinite loop

### Helper Functions

The code assumes the existence of these helper functions that would need to be implemented to interface with the ESP8266:

- `s()` - Sends AT+CWLAP command and returns number of networks found
- `g()` - Gets SSID of network at index i
- `r()` - Gets RSSI of network at index i
- `e()` - Gets encryption type of network at index i (returns 0 if encrypted)

## Internet Connectivity with ESP8266

### Establishing a TCP Connection

To establish a TCP connection using MINT and the ESP8266, you can use this code pattern:

```
// TCP client implementation
// Variables:
// a = target IP octet 1
// b = target IP octet 2
// c = target IP octet 3
// d = target IP octet 4
// p = port number
// s = status

:T a.`.`b.`.`c.`.`d t! p p! `AT+CIPSTART="TCP","`t`,`p /N 1000() s!; // Start TCP connection
:S n! `AT+CIPSEND=`n /N ; // Prepare to send n bytes
:C `AT+CIPCLOSE` /N ; // Close connection
```

### Example: Sending HTTP Request

This example sends a simple HTTP GET request to a web server:

```
// HTTP GET request example
// Set server IP and port
192 a! 168 b! 1 c! 100 d! 80 p!
// Start TCP connection
T
// Send HTTP request
47 S // Length of request
`GET / HTTP/1.1
Host: 192.168.1.100

` // Data to send
// Close connection after receiving response
C
```

## Troubleshooting

Common issues when working with the ESP8266:

1. **No response to AT commands**
   - Verify power connections (3.3V and GND)
   - Ensure CH_PD (chip enable) is connected to 3.3V
   - Check that TX/RX connections are correct and properly level-shifted
   - Verify baud rate settings match

2. **Cannot connect to WiFi network**
   - Verify network SSID and password
   - Ensure network is within range
   - Check if network supports the security type used by ESP8266

3. **Connection unstable or drops**
   - Check power supply (ESP8266 can require up to 300mA during transmission)
   - Improve antenna positioning or add an external antenna
   - Reduce distance to access point

## References

1. [[ESP8266 Datasheet and Documentation](https://www.espressif.com/en/products/socs/esp8266)](https://www.espressif.com/en/products/socs/esp8266)
2. [[TEC-1 Computer Documentation](https://github.com/SteveJustin1963/tec-MINT)](https://github.com/SteveJustin1963/tec-MINT)
3. [[ESP8266 AT Command Reference](https://cdn.sparkfun.com/datasheets/Wireless/WiFi/Command%20Doc.pdf)](https://cdn.sparkfun.com/datasheets/Wireless/WiFi/Command%20Doc.pdf)
4. [[Arduino Support for ESP8266](https://www.exploreembedded.com/wiki/Arduino_Support_for_ESP8266_with_simple_test_code)](https://www.exploreembedded.com/wiki/Arduino_Support_for_ESP8266_with_simple_test_code)
5. [[TEC-1 TCP/IP Stack GitHub Repository](https://github.com/SteveJustin1963/tec-TCPIP)](https://github.com/SteveJustin1963/tec-TCPIP)