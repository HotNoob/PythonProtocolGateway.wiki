## Custom / Editing Protocols
Custom protocols can be created by naming them with name.custom. this will ensure that they do not get overwritten when updating. 

for example, say that you want to modify the eg4_v58 protocol without having to worry about updates overwritting it: 

```
copy eg4_v58.json eg4_v58.custom.json
copy eg4_v58.input_registry_map.csv eg4_v58.input_registry_map.custom.csv
copy eg4_v58.holding_registry_map.csv eg4_v58.holding_registry_map.custom.csv
```

in the configuration for your transport:
```
protocol_version = eg4_v58.custom
```


## pace_bms_v1.3
```
transport=modbus_rtu
protocol_version=pace_bms
```

SOK, jakiper 48v100AH battery and other PACE BMS batteries.

![pace-bms](https://github.com/HotNoob/InverterModBusToMQTT/assets/2180145/1ea28956-5d74-4bdb-9732-341d492d15c3)


RS485 Protocol must be set to: `PACE_MODBUS` 

Plugs into the RS485A port

### rs485a pinout ### 
Pin 1,2,3 or Pin 8,7,6