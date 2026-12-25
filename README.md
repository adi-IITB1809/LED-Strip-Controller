# LED controller

A web page that controls LEDDMX-03 Bluetooth LED strips (the ones used with the LED LAMP app) from Chrome on Android. It has music shows, built-in effects, custom patterns, scenes and timers.

Open the page over `https://`, close the LED LAMP app, tap **Connect** and choose your strip.

Everything is in `index.html`. Sound is analysed in the browser and never recorded. To follow a YouTube tab playing on a computer, the computer sends three loudness numbers to the phone over a direct WebRTC link, set up through the public PeerJS service. Settings stay in the browser.

## Credits

The Bluetooth commands were documented by these projects:

- [user154lt/LEDDMX-00](https://github.com/user154lt/LEDDMX-00)
- [XTimt/LEDDMX](https://github.com/XTimt/LEDDMX)
- [heditrigui/wall-led](https://github.com/heditrigui/wall-led)
- [PUMPKIN97-svg/leddmx-ble-homeassistant](https://github.com/PUMPKIN97-svg/leddmx-ble-homeassistant)

Not affiliated with the makers of LED LAMP.
