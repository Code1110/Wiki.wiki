* [GPIO](#gpio)

##GPIO<a name="gpio"/>
```lua
gpio.mode(1, gpio.OUTPUT)
gpio.write(1, gpio.LOW)
gpio.write(1, gpio.HIGH)

gpio.mode(1, gpio.INPUT)
gpio.read(1) -- returns 0 = low, 1 = high

gpio.mode(1, gpio.INT, gpio.PULLUP)
gpio.trig(1, "down", function(level) print(level) end)
```