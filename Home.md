To open the case, first peel the rubbery sleeve from the front towards the back of the device, like this:

![Peeling the rubbery sleeve from the case](https://github.com/wpwrak/2c42-pix/blob/master/jpg/peel.jpg)

Note that all images are available in a higher resolution. You can see it by using "Open image in new tab" (Chromium et al.), or by going directly to the [repository](https://github.com/wpwrak/2c42-pix/tree/master/jpg)

Next, remove the four T10 screws that hold the two case halves together:

![Four T10 screws hold the case parts together](https://github.com/wpwrak/2c42-pix/blob/master/jpg/case-screws.jpg)

There are two PCBs. At the bottom of the lower of them we have the batteries, the analog front-ends for the oscilloscope part, and a few components that are probably at this place because of the large vertical clearance afforded by the batteries.

![Batteries, measurement circuits, and analog front-ends](https://github.com/wpwrak/2c42-pix/blob/master/jpg/bottom-battery.jpg)

Remove the batteries before proceeding. Careful, their polarity is not clearly marked !

The analog front-ends (AFE) in detail:
![Analog Front-Ends](https://github.com/wpwrak/2c42-pix/blob/master/jpg/afe.jpg)

Zooming in on Channel 1:
![AFE, CH 1](https://github.com/wpwrak/2c42-pix/blob/master/jpg/afe-zoom.jpg)

The next step is to remove the two T10 screws holding the lower PCB. When doing so, you will hear loose parts clacking. These are the isolation sleeves of the DMM receptacles.

On the other (top) side of the bottom PCB we find the measurement circuits, from left to right: BCN connectors for the oscilloscope, analog frontends, ADC, FPGA, a Semic CS7721C all-in-one DMM chip, and the DMM connectors.

![The measurement circuits](https://github.com/wpwrak/2c42-pix/blob/master/jpg/measurement.jpg)

A detailed view of
ADC ([Analog Devices AD9288](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9288.pdf))
and
FPGA ([Lattice LCMXO2-1200HC-4TG100C](https://www.digikey.com/product-detail/en/lattice-semiconductor-corporation/LCMXO2-1200HC-4TG100C/220-1282-ND)),
plus a number of 74x595:

![ADC and FPGA](https://github.com/wpwrak/2c42-pix/blob/master/jpg/adc-fpga.jpg)

At the bottom of the upper PCB, we have USB, what looks like power/charger circuits, and the FPC to the lower board:

![Bottom side of the upper PCB](https://github.com/wpwrak/2c42-pix/blob/master/jpg/usb-power.jpg)

Details:

![Closer view of USB and surroundings](https://github.com/wpwrak/2c42-pix/blob/master/jpg/usb-zoom.jpg)

The topmost PCB side has the MCU ([STM32F103VET6](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F103VET6/497-6443-ND)) and the front panel elements (button contacts, LEDs, LCD FPS):

![MCU and front panel elements](https://github.com/wpwrak/2c42-pix/blob/master/jpg/mcu.jpg)

Last but not least, this is the inside view of the top shell:

![Front shell, seen from the inside](https://github.com/wpwrak/2c42-pix/blob/master/jpg/front-inside.jpg)