Coming v1.1.1
# Base
These are parameters that apply to all transports
```
device_name = 
manufacturer = 
model =
serial_number =
bridge = 
write_enabled = False
Interval = 10
Error_Interval = 60
```
# MQTT
```
###required
Transport = MQTT
Host
Port 
User
Pass
Base_Topic = 
discovery_enabled = True
discovery_topic = homeassistant
```

```
###optional
Json = False
Error_Topic = /error
holding_register_prefix =
input_register_prefix = 
```

# ModBus
```
###required
protocol_version =
Port = 
BaudRate = 
Address = 
```

### analyze_protocol
needs a lot of work. on the todo to improve. low priority
```
analyze_protocol = true
```

when this mode runs, it attempt to read all of the registers of your inverter and attempt to determine which protocol best fits. 
the higher the value, the more likely that the protocol matches. 

```
=== growatt_2020_v1.24 - 710 ===
input register : 405 of 695
holding register : 305 of 561
=== sigineer_v0.11 - 62 ===
input register : 31 of 150
holding register : 31 of 63
=== v0.14 - 60 ===
input register : 19 of 63
holding register : 41 of 101
```

the results above suggests that "growatt_2020_v1.24" is the most likely protocol for the inverter.

### analyze_protocol_save_load
```
analyze_protocol = true
analyze_protocol_save_load = true
```
When enabled, the analyzer will save dump files containing the raw data found while scanning

