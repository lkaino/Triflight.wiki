### BetaflightF3 board

In order to get the feedback wire working on a BetfaflightF3 we need PWM1 (marked M1) for that, we can not use the Triflight default RSSI input pin in this board, since the BFF3 board has some inversion logic on that pin.

In CLI, do a:

    set tri_servo_feedback = EXT1

and move motor 1 to another pin using the standard betaflight resource mapping. In this example we move motor 1 to the PPM (B07) pin with:

    resource PPM 1 NONE
    resource MOTOR 1 B07

And yes, you have to re-solder motor 1 signalwire for that. The PPM pin (B07) is quite close to the M1 pin.

More details on https://rcexplorer.se/forums/topic/triflight-0-7-beta-1/page/4/#post-37431

![BFF3 pins](https://raw.githubusercontent.com/lkaino/Triflight/master/docs/Mh41SmG.jpg)


