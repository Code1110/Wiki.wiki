* [GPIO](#gpio)
* [GPIO ESP32](#gpio32)
* [Timer](#timer)
* [WIFI](#wifi)
* [WIFI ESP32](#wifiesp32)
* [Show globals](#globals)
* [and or](#andor)
* [SNTP](#sntp)
* [Round Number](#round)
* [Strings](#strings)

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

## GPIO ESP32<a name="gpio32"></a>

```lua
gpio.config( { gpio=12, dir=gpio.OUT } )  -- dir=gpio.IN || gpio.OUT || gpio.IN_OUT
gpio.write(12, 0)
```

## Timer<a name="timer"></a>
```lua
t1 = tmr:create()

t1:alarm(1000, tmr.ALARM_AUTO, function()
...
end)

t1:stop()

-- tmr.ALARM_SINGLE = 0
-- tmr.ALARM_AUTO = 1
-- tmr.ALARM_SEMI = 2
```

## WIFI<a name="wifi"></a>

### Constants
```
Status:
0: STA_IDLE
1: STA_CONNECTING
2: STA_WRONGPWD
3: STA_APNOTFOUND
4: STA_FAIL
5: STA_GOTIP

Mode:
1: STATION
2: SOFTAP
3: STATIONAP
0: NULLMODE
```

### Connect

```lua
wifi.setmode(wifi.STATION)  -- wifi.SOFTAP, wifi.STATIONAP

--connect to Access Point
station_cfg =
{
    ssid="TargetSSID",
    pwd="password",
    save=true,  -- save config or not
    auto=true,  -- autoconnect or not -> if not, call wifi.sta.connect()
}
wifi.sta.config(station_cfg)

--enable eventmon:
wifi.eventmon.register(wifi.eventmon.STA_CONNECTED, function(t)
print("Connected to Access Point: "..t.SSID)
end)

wifi.eventmon.register(wifi.eventmon.STA_GOT_IP, function(t)
print("Got IP: "..t.IP)
end)

wifi.eventmon.register(wifi.eventmon.STA_DISCONNECTED, function(t)
    -- this function is being called continuously
    -- after disconnect occours.
    print("Disconnected from Access Point: "..t.SSID.." because "..t.reason)
    if (t.reason == 201) then
        -- NO_AP_FOUND
        print("NO_AP_FOUND")
    end
end)

--In older nodemcu versions:
wifi.sta.config("SSID", "Password")
```

### Print AP list

```lua
-- Print AP list that is easier to read
function listap(t) -- (SSID : Authmode, RSSI, BSSID, Channel)
    print("\n\t\t\tSSID\t\t\t\t\tBSSID\t\t\t  RSSI\t\tAUTHMODE\t\tCHANNEL")
    for bssid,v in pairs(t) do
        local ssid, rssi, authmode, channel = string.match(v, "([^,]+),([^,]+),([^,]+),([^,]*)")
        print(string.format("%32s",ssid).."\t"..bssid.."\t  "..rssi.."\t\t"..authmode.."\t\t\t"..channel)
    end
end
wifi.sta.getap(1, listap)
```

### Create Access Point

```lua
-- create Access Point
wifi.setmode(wifi.STATIONAP, false)

cfg =
{
    ssid="myssid",
    pwd="some8chars",
    auth=wifi.WPA2_PSK,
    save=false
}

wifi.ap.config(cfg)
```

## WIFI EP32<a name="wifiesp32"></a>
```lua
wifi.mode(wifi.STATION)

wifi.sta.on("got_ip", function(ev, info)
  print("Got IP:", info.ip, "netmask", info.netmask, "gw", info.gw)
end)

wifi.start()

station_cfg={}
station_cfg.ssid="ssid"
station_cfg.pwd="pwd"
station_cfg.save=true  -- save config or not
station_cfg.auto=true  -- autoconnect or not -> if not, call wifi.sta.connect()
wifi.sta.config(station_cfg)
```

## Show globals<a name="globals"></a>

```lua
-- globals:
for k,v in pairs(_G) do print(k,v) end

-- loaded modules:
for k,v in pairs(package.loaded) do print(k,v) end
```

## and or<a name="andor"></a>

```lua
rssi = (type(wifi.sta.getrssi) ~= "nil") and wifi.sta.getrssi() or 0
```

## SNTP<a name="sntp"></a>

```lua
sntp.sync(nil, function () 
	local sec, usec = rtctime.get()
end)

-- format to CH-Date:
local tm = rtctime.epoch2cal(rtctime.get())
local d = string.format("%02d.%02d.%04d %02d:%02d:%02d", tm.day, tm.mon, tm.year, tm.hour, tm.min, tm.sec)
```

## Round Number<a name="round"></a>

```lua
=string.format("%.1f", 12.99894)
```

## Strings<a name="strings"></a>

* http://lua-users.org/wiki/StringLibraryTutorial

```lua
=string.byte("A")
65

=string.char(65)
"A"

=tonumber("2")
2

```