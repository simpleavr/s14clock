

## S14 Clock





**Bar shaped, web synchronized word clock featuring 24 or 12 characters, 14 segment LED display**




<iframe width="560" height="315" src="https://www.youtube.com/embed/q_kRyNXgdq0" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
<br><br>


**2023-06-07** V3 hardware (24 characters) released, 74HC154 eliminated. New circuit design adds charlieplexing to led multiplexing to simplify design. No more SMD to solder makes a more robust kit.




### Description



This is a web synchronized clock featuring 14 segment LED displays, allowing spelled word time display options, plus various numeric character sets.

The S14Clock is available for purchase from store139 on Tindie ([S14-12](https://www.tindie.com/products/29601/) / [S14-24](https://www.tindie.com/products/29619/)).

If you are building this project, there are additional tips in the [project wiki page](https://github.com/simpleavr/s14clock/wiki).

Github repository, [my github repository](https://github.com/simpleavr/s14clock)

Firmware Installer [click here](./install.html).


 <img src="images/s14-12-24_00.JPG" alt="IMG" style="border:2px solid #555;margin-right:10px" width="360"/> <img src="images/s14-24-12_01.JPG" alt="IMG" style="border:2px solid #555;margin-right:10px" width="360"/>

Two versions of 12 (S14-12) and 24 (S14-24) characters were created, with same functionality. The clock offers various display formats and options. It can also be used as an internet display, accepting messages via a web page.

A single tactile button is used to advance one of the eight preset display formats / messages. The same button when press-n-hold allows cycling between various display transition effects.

A countdown timer can also be activated via double tapping the button. Setup is done via a web interface that allow for 8 preset display formats / messages.



### Main Features


- Web based WIFI setup, upon initial usage.
- Web based configuration, to preset up to 8 display formats or messages.
- Date time formats via strftime() c library standard.
- Ad-hoc message via web page posting.
- Synchronize date time via ntp.org time server.
- Various setting including automatic cycling of messages, alternate numeric symbols, etc.
- Employs ESP32 S2 Mini, with open source code via github.
- S14-24 24 characters dimension 200mm x 32mm x 30mm (approx. 8" x 1-1/4" x 1-1/4")
- S14-12 12 characters dimension 100mm x 30mm x 30mm (approx. 4" x 1-1/4" x 1-1/4")

### Technical Details

- Employs the WiFiManager library (captive portal) for entering WIFI credentials.
- Firmware can be updated over WIFI (OTA) from the clock's own web page.
- Full use of ESP32 S2 Mini IO pins to perform LED multiplexing and charlieplexing.
- Access of IO registers directly and timer interrupts for efficient multiplexing.

### Initial Setup

The device must be connected to your home network in order to gain time server access via the internet. You will need to provide your home network name (SSID) and password via the setup portal the clock provides on first use.

Power up your S14Clock, you should see the message "CONNECTING.." after a brief display checkup. If no WIFI credentials are saved yet, the clock starts its own access point and shows its name (e.g. "ESP-1A2B3C") on the display.

 <img src="images/s14-24-12_04.JPG" alt="IMG" style="border:2px solid #555;margin-right:10px" width="360"/>

Use your phone or computer and locate the AP with SSID "ESP-??????" (the name shown on the display), connect with password "12345678".

The setup page should open by itself (captive portal). If it does not, browse to http://192.168.4.1.

Choose "Configure WiFi", select your home network from the list, enter its password and hit "Save".

The setup portal stays open for 5 minutes. If nothing is saved in that time the clock briefly shows "NO WIFI", then "STANDALONE", and runs in standalone mode without WIFI; press the 'RST' button to try again.

 <img src="images/ap02.png" alt="IMG" style="border:2px solid #555;margin-right:10px" width="240"/> <img src="images/ap03.png" alt="IMG" style="border:2px solid #555;margin-right:10px" width="240"/>

Your S14Clock should connect to your home network and will start to work after showing its IP address briefly. If needed, you can restart the S14Clock via the hardware reset ('RST') button on the back.

### Application Notes (Clock Unit)

The S14Clock make use of the button on the ESP32 module for local functionalities, at the back of the clock unit, there are 2 buttons, the button marked 'RST' is a power reset button. The button marked '0' is the application button;

 <img src="images/s14_back.JPG" alt="IMG" style="border:2px solid #555;margin-right:10px" width="360"/>

- Single press advances (cycles) the 8 preset display format / messages.
- Press-n-hold advances the display transition effect, subsequent presses cycles to the next transition effect.
- Double press in quick succession starts the countdown / countup timer with the preset countdown / countup message. Double presses again when clock unit is already in countdown mode will advance the countdown time. Single key press cancels the countdown timer.

### Application Notes (Web Server)

Upon power up the S14Clock will show its IP address briefly. The S14Clock runs a web server for configuration and customization. Enter the IP address via a browser to access the application server.

The **primary buttons** at the top of the page serve the following purposes:

- **Count Down** turns the display into a countdown timer, additional press on this button advances the countdown time.
- **Advance Display** cycle to the next display format, as setup via "Display Content" entries.
- **Reset Configuration** resets S14Clock to preset default configuration values.
- **Reset WIFI Credentials** forget current WIFI credentials and restart into WIFI setup mode.
- **Firmware Update** opens the over-the-air (OTA) firmware upload page (`/update`).
- **Use** button to confirm use of system discovered Posix TZ (timezone) configuration.

 <img src="images/s14web_01a.png" alt="IMG" style="border:2px solid #555;margin-right:10px" width="240"/>

**Ad-hoc messages** can be entered and sent via the **One-time Message** box below the configuration form. If entered text is prefixed with ~x or ~X, message will expire in 10 or 60 seconds and clock will return to previous display content.

Eight sets of **display contents** (left plus right aligned text and tokens) can be configured, along with checkboxes to turn them on and off. The "on" contents will be cycled through the cycle / advance display button.


 <img src="images/s14web_02.png" alt="IMG" style="border:2px solid #555;margin-right:10px" width="240"/>

A separated **countdown content display** set is used specifically for countdown function.

Optional **Alternate NTP Server** entry if you want a different or local NTP server setup.

**Posix TZ** entry, if entered, allows Posix Time Zone string to describe GMT offset, daylight saving time details, this can be populated automatically from the **Use** button at the top of the page after user verify the zone discovery result is reasonable.

Tokens are used to substitute current date time elements and also font used. Their usage can be found in the "Format Control" section below.

The rest of the configuration parameters are self-explanatory: Countdown Increment, Transition Effect, Cycle Seconds (0 for no content cycling), Brightness (0–3), Rotate (when display is turned upside down), All Caps, All Transitions (cycle through all transition effects), and GMT Time Zone. Alternate character sets (Kanji, Flower Code, Vertical numerics, and Aurebesh) are enabled per slot using format tokens (`~1`–`~4`).

The **Format Control** section explains how tokens can be used to display various date time elements, plus other special features in S14Clock: builtin features are in the format of tilde + code (ex. ~W), strftime() tokens in the format of percent + code (ex. %H), where strftime() is a C language function for date time formatting.

Changes to **Time Zone**, **NTP Override**, or **Posix TZ** take effect immediately after clicking **Save Configuration**. Using **Posix TZ** is recommended because it covers both the GMT offset and automatic daylight saving time switching.


### Startup Options



Upon startup or hardware reset, the clock unit will show briefly various messages, pressing button 0 (of the S2 Mini board) at various stages will allow for certain operations.

Upon power-up, display will show "OOOOOOOOOOOO..." for 0.7 seconds, followed by "************..." for 0.4 seconds, it will then show the firmware and hardware versions for 2 seconds.



During the show of "OOOOOOOOOOOO...", press and hold button 0 to **reset the WIFI credentials**. The display counts down 3 seconds ("HOLD 3s TO RESET" / "3s TO RESET"); keep holding until the countdown finishes. The display flashes "WIFI SETTINGS CLEARED" ("WIFI CLEARED" on S14-12) and proceeds directly into the WIFI setup portal. Holding button 0 when "CONNECTING.." appears starts "CONFIG MODE" directly without clearing saved credentials.



During the show of versions, "FWx.xx HWxxx", press button 0 will force the clock unit to enter a **burn-in** mode, and the clock unit will operate the display mechanism without WIFI and NTP connection.


### Firmware Update

Potential bug fixes and feature enhancements will be provided in [my github repository](https://github.com/simpleavr/s14clock). 

There are two ways to update: over WIFI (OTA) from the clock's own web page, or over USB with the web installer.

#### Over WIFI (OTA)

OTA update is available on clocks running firmware 2.04 or later. Clocks with older firmware need a one-time update over USB first.

1. Download the firmware file, [firmware_204.bin](./bin/firmware_204.bin), to your computer.
2. Enter the clock's IP address in a browser (the clock shows it briefly at power up), then click **Firmware Update**. You can also go directly to `http://<clock-ip>/update`.
3. Choose the downloaded `.bin` file and click **Update Firmware**.
4. The clock shows "UPDATING" with a progress percentage, then "UPDATE OK" and restarts on its own. This takes 30 to 60 seconds. Do not disconnect power while it updates.

Your settings and WIFI credentials are kept. If the update fails or is interrupted, the clock keeps running its old firmware and you can try again.

Only upload the firmware file (`firmware_xxx.bin`). The bootloader and partition files are for the USB installer only.

#### Over USB

You need a modern / recent browser that supports Web-Serial-API (Chrome or Edge, not Firefox) to use the [Firmware Installer](./install.html).

1. Put the S2 Mini in bootloader mode while connecting it to your computer: hold down button **0**, plug in the USB cable, then release button **0**.
2. If the S2 Mini is already connected, you can instead hold down button **0**, press and release **RST**, then release button **0**.
3. Open the [Firmware Installer](./install.html), pick the firmware version, click **Connect** and select the S2 Mini's serial port.
4. When the install is done, press **RST** to start the clock.

### Components and Assembly

 <img src="images/s14_parts.JPG" alt="IMG" style="border:2px solid #555;margin-right:10px" width="360"/>



- 1× ESP32 S2 Mini module, w/ male headers
- ~~1x 74HC154D 4-16 line decoder (not needed for S14-12)~~
- 4x 3692AS common cathode 14 segments 6 digits LED module (2x for S14-12)
- 2x 8x2 female header
- 4x M3 16mm steel screws
- 4x M3 steel nuts
- 4x M3 8mm black acrylic spacers
- 1x laser cut acrylic filter / front panel



Component placement follows printed circuit board footprints. As all components are symmetrical, please observe orientation when placing. Apart from that the soldering process is straightforward.



### Schematic and Source Code

```
           (S14-24V3 Clock) **latest design, replaces S14-24, eliminates 74HC154**
           ESP32 S2 MINI
         -----------------                             2x 3692AS LED Displays
        |                 |                  _____________________________________
        |           row 0 |---------------->|D1  ___                         ___  |
        |           row 1 |---------------->|D2 |\|/|    _________________  |\|/| |
        |           row 2 |---------------->|D3  - -   ___________________   - -  |
        |           row 3 |---------------->|D4 |/|\|                       |/|\| |
        |           row 4 |---------------->|D5  ---                         ---  |
        |           row 5 |---------------->|D6  A B C D E F 1 2 H J K L M N dp   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                  ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |           row 6 |---------------->|D1     ___ a                         |
        |           row 7 |---------------->|D2   f|\|/|b (hjk)                   |
        |           row 8 |---------------->|D3     - - g G                       |
        |           row 9 |---------------->|D4   e|/|\|c (nml)                   |
        |           row 10|---------------->|D5     === d                         |
        |           row 11|---------------->|D6                                   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                      | | |                     | |
        |           com 0 |----------------------+ | |                     | NC
        |           com 1 |------------------------+ |  /................/ |
        |           com 2 |--------------------------+                     |
        |           .   ..| ....     similar to all common lines     ..../ |
        |           .   ..|    ....                                        |
        |           com 13|------------------------------------------------+ 
        |                 |    **digits become segments, and segments become digits in this charlieplexing configuration**
        |                 |                            2x 3692AS LED Displays
        |                 |                  _____________________________________
        |           com 0 |---------------->|D1  ___                         ___  |
        |           com 1 |---------------->|D2 |\|/|    _________________  |\|/| |
        |           com 2 |---------------->|D3  - -   ___________________   - -  |
        |           com 3 |---------------->|D4 |/|\|                       |/|\| |
        |           com 4 |---------------->|D5  ---                         ---  |
        |           com 5 |---------------->|D6  A B C D E F 1 2 H J K L M N dp   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                  ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |           com 6 |---------------->|D1     ___ a                         |
        |           com 7 |---------------->|D2   f|\|/|b (hjk)                   |
        |           com 8 |---------------->|D3     - - g G                       |
        |           com 9 |---------------->|D4   e|/|\|c (nml)                   |
        |           com 10|---------------->|D5     === d                         |
        |           com 11|---------------->|D6                                   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                      | | |               | | | | |
        |           row 0 |----------------------+ | |               | | | | NC
        |           row 1 |------------------------+ |  /............/ | | |
        |           row 2 |--------------------------+                 | | |
        |           .   ..| ....     similar to all row lines    ..../ | | |
        |           row 11|--------------------------------------------+ | |
        |           com 12|----------------------------------------------+ |
        |           com 13|------------------------------------------------+ 
        |                 |             
        +-----------------+  * actual io pin to row / col map depends on PCB version

           (S14-12 Clock)
           ESP32 S2 MINI
         -----------------                             2x 3692AS LED Displays
        |                 |                  _____________________________________
        |           row 0 |---------------->|D1  ___                         ___  |
        |           row 1 |---------------->|D2 |\|/|    _________________  |\|/| |
        |           row 2 |---------------->|D3  - -   ___________________   - -  |
        |           row 3 |---------------->|D4 |/|\|                       |/|\| |
        |           row 4 |---------------->|D5  ---                         ---  |
        |           row 5 |---------------->|D6  A B C D E F 1 2 H J K L M N dp   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                  ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |           row 6 |---------------->|D1     ___ a                         |
        |           row 7 |---------------->|D2   f|\|/|b (hjk)                   |
        |           row 8 |---------------->|D3     - - g G                       |
        |           row 9 |---------------->|D4   e|/|\|c (nml)                   |
        |           row 10|---------------->|D5     === d                         |
        |           row 11|---------------->|D6                                   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                      | | |                     | |
        |           com 0 |----------------------+ | |                     | |
        |           com 1 |------------------------+ |  /................/ | |
        |           com 2 |--------------------------+                     | |
        |           .   ..| ....     similar to all common lines     ..../ | |
        |           .   ..|    ....                                        | |
        |           com 13|------------------------------------------------+ |
        |           com 14|--------------------------------------------------+
        |                 |             
        +-----------------+  * actual io pin to row / col map depends on PCB version


           (S14-24 Clock) **obsolete, replaced by S14-24V3**
           ESP32 S2 MINI
         -----------------                             4x 3692AS LED Displays
        |                 |                  _____________________________________
        |           row 0 |---------------->|D1  ___                         ___  |
        |           row 1 |---------------->|D2 |\|/|    _________________  |\|/| |
        |           row 2 |---------------->|D3  - -   ___________________   - -  |
        |           row 3 |---------------->|D4 |/|\|                       |/|\| |
        |           row 4 |---------------->|D5  ---                         ---  |
        |           row 5 |---------------->|D6  A B C D E F 1 2 H J K L M N dp   |
        |                 |                  ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |                  ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |           row 6 |---------------->|D1                                   |
        |           row 7 |---------------->|D2                                   |
        |                 |    +--- Y0|---->|D3                                   |
        |                 |    |    Y1|---->|D4                                   |
        |                 |    |    Y2|---->|D5                                   |
        |            3.3V |----|VCC Y3|---->|D6                                   |
        |              __ |    |      |      ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |              EN |--->|EN0   |      ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |                 |    |    Y4|---->|D1                                   |
        |       address 0 |--->|    Y5|---->|D2                                   |
        |       address 1 |--->|    Y6|---->|D3                                   |
        |       address 2 |--->|    Y7|---->|D4                                   |
        |       address 3 |--->|    Y8|---->|D5                                   |
        |                 |    |    Y9|---->|D6                                   |
        |                 | +--|EN1   |      ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |             GND |-+--|GND   |      ____|_|_|_|_|_|_|_|_|_|_|_|_|_|_|____
        |                 |    |   Y10|---->|D1                                   |
        |                 |    |   Y11|---->|D2                                   |
        |                 |    |   Y12|---->|D3                                   |
        |                 |    |   Y13|---->|D4                                   |
        |                 |    |   Y14|---->|D5                                   |
        |                 |    |   Y15|---->|D6                                   |
        |                 |    +------+      ----|-|-|-|-|-|-|-|-|-|-|-|-|-|-|----
        |                 |    74HC154D          | | |                     | |
        |                 |                      | | |                     | N.C
        |           com 0 |----------------------+ | |                     |  
        |           com 1 |------------------------+ |  /................/ |  
        |           com 2 |--------------------------+                     |  
        |           .   ..| ....     similar to all common lines     ..../ |  
        |           .   ..|    ....                                        |  
        |           com 13|------------------------------------------------+  
        |                 |             
        +-----------------+  * actual io pin to row / col map depends on PCB version

```
The IO pin mappings between ESP32 and the LED modules are not shown in the schematic. They are defined in `s14clock_firmware/zf1.pl` (which generates `map.h`), and the firmware automatically detects the hardware revision (V2, V2L, or V3) at boot. Please consult the source code for details.

This is an open source project. Source code and build instructions can be found in [my github repository](https://github.com/simpleavr/s14clock)



