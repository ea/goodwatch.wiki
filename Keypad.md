This is the keypad layout, described in terms of CC430 IO pins.  When
the 7 key is pressed, for example, pin 2.2 will be bridged to 2.3.


```
      2.2  2.1  2.0  1.7
       |    |    |    |
2.3----+----+----+----+
       |    |    |    |
2.4----+----+----+----+
       |    |    |    |
2.5----+----+----+----+
       |    |    |    |
2.6----+----+----+----+
       |    |    |    |
```


The keypad has nine pins, but only eight of them seem to be routed.
The left most keypad, which matches to pin 2.7, is not used, so this
was changed to the buzzer in the [[GoodWatch20]].
