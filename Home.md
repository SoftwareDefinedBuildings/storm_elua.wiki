# Storm embedded Lua

Automatically available to you in every Lua program on the storm are a bunch of utilities that let you interact with the hardware, and write more concise firmware. This documents them:

## STORM.IO

These functions are used for manipulating gpio pins

#### storm.io.set_mode(direction, pin1, pin2, pin3 ... )
**direction := storm.io.{INPUT, OUTPUT}**
**pin := [storm.io.D{0..13}, storm.io.A{0..5}]**
This sets the direction of a pin. There is no default direction of a pin, so you should not assume that a pin will have a particular direction upon boot (although it is most often input).
#### storm.io.set(value, pin1, pin2, pin3 ... )
**value := [0, 1, storm.io.TOGGLE]**
**pin := [storm.io.D{0..13}, storm.io.A{0..5}]**
For an output pin, set it high(1) or low(0).

#### storm.io.get()
#### storm.io.getd()
#### storm.io.set_pull()
#### storm.io.watch_single()
#### storm.io.watch_all()
#### storm.io.cancel_watch()

#### storm.os.now()