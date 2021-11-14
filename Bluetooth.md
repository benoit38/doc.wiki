Nordic webinar on Bluetooth: (very informative such as the one BLE advertising)
https://webinars.nordicsemi.com/everything-you-need-to-know-about-4
Alexa gadget: unfortunately cannot initiate event without a 40s skill session:
https://webinars.nordicsemi.com/talking-to-amazon-alexa-using-nrf-5
Banglejs.v2 Bangle v2:
https://www.espruino.com/Bangle.js2
Bangle.js layout.js library:
http://forum.espruino.com/conversations/367445/
Default locked screen to save battery but wakeOnTap to unlock it using accelerometer and lock event:
http://forum.espruino.com/conversations/366869/#comment16211790
Detecting movement using magnetometer (by Gordon Williams) and average calculation:
http://forum.espruino.com/conversations/301185/
Accelerometer (DC or AC ones) usually include g attraction and other dynamic is not accurate enough to be used! so mostly static usage!:
http://forum.espruino.com/conversations/349619/

Nordic long range setup with nrf52840 (rev C?):https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/testing-long-range-coded-phy-with-nordic-solution-it-simply-works-922075585
uf2 (often called usb) bootloader (replacing openbootloader) using nrfutil:
https://wiki.makerdiary.com/nrf52840-mdk-usb-dongle/programming/
nrf52840:https://www.youtube.com/watch?v=kyPKIRQIacI
wasp-os (micropython)
https://www.youtube.com/watch?v=VJoDtMy-4pk
espruino:
P8 watch eucWatch=lots of espruino example including full DFU stepsalso app loaderhttps://enaon.github.io/eucWatch/tools/hackme/
official espruino app loader (web-based):https://espruino.github.io/EspruinoApps/#
P8 watch (espruino pinout like vibration motor)
https://github.com/gerardwr/P8/blob/master/P8EspruinoModule.js
https://github.com/ferrygun/micro-bit-FallDetector/blob/master/falldetector.js
noble/host ble to nrf:
https://community.openhab.org/t/govee-dreamcoulour-led-strips/84435/8 
SW dev env:Sparkfun tutorial using arm gcc toolchain:
https://learn.sparkfun.com/tutorials/nrf52840-advanced-development-with-the-nrf5-sdk/setting-up-the-nrf5-sdk
VS Code with jlink and nrf dev kit!
https://www.programmersought.com/article/56253726103/
HW dev env:
jlink hack to 3.3v: for SWD on 3.3 dev only with need for feeding back target voltage reference!
https://jaycarlson.net/2017/08/18/make-j-link-less-annoying-two-wire-3-3v-power-fix/nrfjprog -i<serial number of jlink> is returned
C:\Users\u1>nrfjprog --deviceversion  (very usefull to check SWD is properly connected)
NRF52840_xxAA_REV2 (returned by MKD nrf52840 dongle : maker diary 17€ on amazon.fr)
nrfjprog --deviceversion
NRF52840_xxAA_REV1 (returned by SMAQ3 smartwatch from alibaba 24+10=transport+14=taxes)

OS for low-end IOT device (event-based vs multi-thread):
https://hal.inria.fr/hal-01245551/document
Suiveur de ligne microbit Noah Mini-move:
https://www.robot-advance.com/userfiles/www.robot-advance.com/files/add-on-following-line-kitronik-datasheet.pdf
Nice tutorial for different ways of programming nrf52840 (swd, uf2...):
https://devzone.nordicsemi.com/nordic/short-range-guides/b/getting-started/posts/nrf52840-dongle-programming-tutorial "use strict"; const BBCMicrobit = require('bbc-microbit') const EVENT_FAMILY = 8888; const EVENT_VALUE_ANY = 0; 
 console.log('Scanning for microbit'); BBCMicrobit.discover(function(microbit) { console.log('\tdiscovered microbit: id = %s, address = %s', microbit.id, microbit.address); 
 
 microbit.on('event', function(id, value) { console.log('\ton -> micro:bit event received event: %d value: %d', id, value); 	if(value == 18) 		require('child_process').spawn('sh', ['call.sh'], {stdio: 'inherit'}); }); 
 microbit.on('disconnect', function() { console.log('\tmicrobit disconnected!'); process.exit(0); }); 
 console.log('connecting to microbit'); microbit.connectAndSetUp(function() { console.log('\tconnected to microbit'); console.log('subscribing to event family, any event value'); microbit.subscribeEvents(EVENT_VALUE_ANY, EVENT_FAMILY, function() { console.log('\tsubscribed to micro:bit events of required type'); }); }); 
 });mutex in javascript (promise-based):
https://stackoverflow.com/questions/51086688/mutex-in-javascript-does-this-look-like-a-correct-implementation 
Bluetooth with phone:
https://community.appinventor.mit.edu/t/uart-with-micro-bit-and-app-inventor/8935

Bluetooth with puck.js (espruino):https://www.espruino.com/About+Bluetooth+LE
Algorithme classique et structure de donnees:
https://github.com/trekhleb/javascript-algorithms 

Joystick to control 2 motors:
https://gist.github.com/thesilverlining32/b1e24c4c3f345de616921e365dc54a49