# Construction Guide

Let's go through a step by step soldering and assembly of the Goodwatch30 board. 

## Hot Air Soldering

Hot air rework station is probably necessary for balun only. All other components can be easily soldered with a fine tipped soldering iron, thin solder wire or solder paste and lots of flux. That being said, I find it easier to do the whole thing with hot air station and then do touch up with a soldering iron. Also, I don't have a solder paste stencil, so I'll be applying it by hand.

To start off, lets do the MCU first. This is entirely too much solder paste, but it can easily be cleaned up later.
![0_paste_pad](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/0_paste_pad.png)

Orient the MCU correctly and place it on top. It doesn't have to be perfectly aligned as surface tension of melted solder will pull it in place. 
![1_paste_mcu.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/1_paste_mcu.png)

When all the solder reflows, if the MCU isn't properly aligned, you can touch it with tweezers to put it in the correct place. 
![2_mcu_hotair.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/2_mcu_hotair.png)

Too much solder paste will likely bridge pins. 
![3_mcu_blobs.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/3_mcu_blobs.png)

This also easily happens with hand soldering but is easily fixed with solder wick.
![4_mcu_blobs_cleanded.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/4_mcu_blobs_cleanded.png)
This is the reason we do the MCU first. It's much easier to fix these bridges when other components aren't in the way. 

Now, repeat the same process with the radio subsystem. Choose the appropriate filter and balun that you want and pay attention to component orientation. If you are doing these by hand, I suggest doing the bigger components first. 
![5_radio_subsystem.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/5_radio_subsystem.png)

Pay no attention to leftover dots of solder and flux residue, we'll clean that up with alcohol after the whole board is done. 

Hard part is done, just a few components on the left and then the other side of the board. 
![6_board_top.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/6_board_top.png)

Bottom part of the board has only 4 required components, all easily done either by hand or with hot air.

![7_board_bottom.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/7_board_bottom.png)

And that's it. Give the whole board a wash in isopropyl alcohol , inspect it for solder bridges and we are done!
![8_done_and_clean.png](https://github.com/ea/goodwatch/blob/construction_photos/photos/soldering/8_done_and_clean.png)

Now, consult the bootstrap loader page on how to build and flash the firmware. After that, we can continue on assembling the watch case. 

