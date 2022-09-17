# Components
* Raspberry PI (3 b+ in my case)
* Energine remote control socket(s) https://energenie4u.co.uk/catalogue/product/ENER002-2PI
* Humidifier with a hose 
  * The reptile fogger varieties tend to work best. Whichever one you go for, _it is crucial that it can be controlled - that is, turned on and off - by having its power cut / renewed_. 
* Zigbee humidity sensors (the Aqara-Xiaomi line works well from my experience)
* CC2531 sniffer stick **and** the downloading & debugging cables necessary to flash the relevant software onto it.
  * https://nl.aliexpress.com/item/32907079395.html
  * https://nl.aliexpress.com/item/32810938514.html
* Shotgun fruiting chamber with an extra hole for the humidifier hose


# Functionality
A single python program periodically checks whether the humidity data supplied by the sensors is below a certain threshold. Whenever a low enough humidity is detected, the remote-controlled socket is turned on for a short period of time during which it supplies power to the humidifier.
Sensors measure the humidity & broadcast its value via the zigbee protocol -> the sniffer stick picks up this data and stores it -> the Python program checks the humility values & signals the Energine remote control socket to turn on, supplying the humidifier with power for a set length of time.
