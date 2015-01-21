# Storm embedded Lua

Automatically available to you in every Lua program on the storm are a bunch of utilities that let you interact with the hardware, and write more concise firmware. This documents them:

## STORM.IO

These functions are used for manipulating gpio pins

#### storm.io.set_mode(direction, pin1, pin2, pin3 ... ) -> nil

    direction := storm.io.{INPUT, OUTPUT}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

This sets the direction of a pin. There is no default direction of a pin, so you should not assume that a pin will have a particular direction upon boot (although it is most often input).

#### storm.io.set(value, pin1, pin2, pin3 ... ) -> nil

    value := {0, 1, storm.io.TOGGLE}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

For an output pin, set it high(1) or low(0).

#### storm.io.get(pin1, pin2, pin3 ... ) -> val1, val2, val3 ...

    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

Get the schmitt trigger filtered value of a pin. This only works if the pin is an input. It will not return the current drive value of an output pin, use storm.io.getd() for that.

#### storm.io.getd(pin1, pin2, pin3 ... ) -> val1, val2, val3 ...

    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

Get the current drive value of the pin (what would be driven if the pin were an output).

#### storm.io.set_pull(mode, pin1, pin2 ... ) -> nil

    mode := {storm.io.PULL_{NONE, UP, DOWN, KEEP}}
    pin := {storm.io.D{0..13}, storm.io.A{0..5}}

Activate internal pullup/pulldown current sources. These are useful for lightly driving a line, often with buttons or keypads.

## TODO

There are many more functions, this is a work in progress