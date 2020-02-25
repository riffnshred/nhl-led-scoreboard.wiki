There are many ways to build this scoreboard and here I'll post the different setups the community tested and the we know work.

## Bill of material
What you need is basically.
* A raspberry pi (Zero WH, 3B+, 3A+, 4B)
* [A Class 10 micro sd card (8GB or more)](https://www.amazon.com/SanDisk-Ultra-microSDXC-Memory-Adapter/dp/B073K14CVB/)
* A 64x32 LED matrix board (See below to choose the right one for you)
* Either the Adafruit RGB Matrix HAT or the Adafruit RGB Matrix Bonnet. 
* A [5V 4A (4000 mA) Power supply](https://www.amazon.com/ALITOVE-Converter-5-5x2-1mm-100V-240V-Security/dp/B078RT3ZPS/). 4A is the minimum you will need, but I strongly suggest at least 8 or 10A. More details below.
* A precision screwdriver kit ([like this one](https://www.amazon.com/ORIA-Screwdriver-Professional-Precision-Smartphone/dp/B01E16J6RQ/)

## Choosing the right LED matrix board.
Matrix board comes in different size and they are defined by the spacing between each LED. So when you see a 64x32 P3 LED matrix, this means there is 3mm separating each LED. This is really important because the closer the LED are from each other the harder it is to read from a distance. 

P3: Optimal distance is about 2 meters (6.5 feet). Perfect for desktop and small room.
P4: Great for any indoor situation. It might be a bit too large for desktop.
P5: Perfect for Garage and workshops. Great for indoor and outdoor.
P6: Optimal for outdoor, like displayed from a window or on a balcony.

### Where to buy
If you are new to the world of electronics, I strongly recommend ordering your matrix from a reputable seller like Adafruit and Sparkfun. They are more expensive, but you are sure to have a matrix that was tested and will work. 

[Adafruits Matrix boards](https://www.adafruit.com/?q=64x32)

Of course, you can buy these kinds of matrix a bit everywhere now. Aliexpress is filled with options and not all work with the Adafruit HAT/Bonnet or the [rgb-led-matrix repository](https://github.com/hzeller/rpi-rgb-led-matrix). 

The specs to look for are:
* Type of connector needs to be a HUB75
* Scan rate of 1:16
* Pixel configuration 1R 1G 1B

Even with these specs, there is a chance that the matrix board won't work for all sorts of reasons. If you order from these shops and have trouble running your board, look at the issues on the rgb-led-matrix repo and you might find a solution there.

## Solderless setup
If you don't own a soldering iron, you can order a Raspberry Pi Zero WH with a pre-soldered header and the bonnet. 

## Power requirements
to be continued