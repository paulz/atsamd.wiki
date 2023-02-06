1. Put the board into boot loader mode

Double click the button on the NeoTrinkey board and it turns all LED first red then green.

2. Run this command



As described in README: https://github.com/paulz/atsamd/tree/master/boards/neo_trinkey
```
cd ../boards/neo_trinkey
cargo hf2 --release --example usb_morse --features usb,leds
```


3. Connect to the board via USB:

```
screen /dev/cu.usbmodemTRINKEY_MORSE1
```