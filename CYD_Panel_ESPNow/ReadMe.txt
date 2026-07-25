CYD_Panel_ESPNow Release 1.0.1 (July 2026)

CYD_Panel_ESPNow is an Arduino libray remotely access a Cheap Yellow Display running CYD_Panel and the ESPNow sketch.
CYD_Panel_ESPNow can only be used on ESP boards (ESP23 ESP8266)

Cheap Yellow Display (CYD)
  The Cheap Yellow Display is a specific module based on the ESP32 wroom, 320 x 240 TFT display and a Touch screen.
	While running the CYD_Panel library and the ESPNow sketch provided in the examples the CYD_Panel_ESPNow library can be used 
	on a different ESP board to connect to the CYD_Panel. 

Required underlying libraries
  The remote functionality used by CYD_Panel_ESPNow is implemented using the esp_now and Wifi libraries for ESP .

Installing the CYD_Panel_ESPNow library
  CYD_Panel_ESPNow can be installed as a standard Arduino .zip library.
  . In the Arduino IDE select: Sketch->Include Library->Add .ZIP Library...
  . Select CYD_Panel.zip from your download location.

Examples
  See examples in: myDocuments\Arduino\libraries\CYD_Panel_ESPNow\examples

Extras
  See Quick reference in: myDocuments\Arduino\libraries\CYD_Panel_ESPNow\extras

Release Notes V1.0.1
 . Message handling on CYD changed to avoid lengthy processing in the callback.
 . Small changes to support various int types on ESP8266 and Arduino Nano ESP32.
 . Example comments were updated.

V1.0.1 is backward compatible with 1.0.0
Recompiling previous implementations  will work unchanged.

CYD_Panel_ESPNow V1.0.1 was built and tested using Arduino 2.3.10 IDE
