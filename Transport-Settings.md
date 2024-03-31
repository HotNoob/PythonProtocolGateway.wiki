Coming v1.1.1
# Base
Interval = 10
Error_Interval = 60

# MQTT Specific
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
device_name = 
model =
serial_number =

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