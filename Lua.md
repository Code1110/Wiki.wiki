* [GPIO](#gpio)
* [WIFI](#wifi)

## GPIO<a name="gpio"></a>

```lua
gpio.mode(1, gpio.OUTPUT)
gpio.write(1, gpio.LOW)
gpio.write(1, gpio.HIGH)

gpio.mode(1, gpio.INPUT)
gpio.read(1) -- returns 0 = low, 1 = high

gpio.mode(1, gpio.INT, gpio.PULLUP)
gpio.trig(1, "down", function(level) print(level) end)
```

## WIFI<a name="wifi"></a>

```lua
wifi.setmode(wifi.STATION)  -- wifi.SOFTAP, wifi.STATIONAP

--connect to Access Point
station_cfg={}
station_cfg.ssid="NODE-AABBCC"
station_cfg.pwd="password"
station_cfg.save=true  -- save config or not
station_cfg.auto=true  -- autoconnect or not -> if not, call wifi.sta.connect()
wifi.sta.config(station_cfg)

--In older nodemcu versions:
wifi.sta.config("SSID", "Password")
```