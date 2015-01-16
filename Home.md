# WearebLED

## Features

### Sensorik

* Standalone: Sensoren werden direkt an den Arduino angeschlossen, Programme/Effekte koennen durch Taster/Potis gewechselt und eingestellt werden
* Smartphone: Ueber Bluetooth Datenlink koennen verschiedene Programme/Effekte eingestellt werden, Sensoren des Smartphones koennen genutzt werden um die Farbgebung etc. zu beeinflussen.

### Synchronisation

#### Wie zu realisieren?

* Ueber Funkmodule direkt am Arduino (zB NRF24, RFM12 oder Wifi) (Con: Reichweite), oder
* Ueber die Smartphones (Master/Slave Funktion in der Steuerapp, synch ueber Server (Con: Latenz)

### Proximity-Reactive

Wenn man in der Naehe eines anderen Nodes ist, aendert sich der Leuchteffekt/synchronisieren sich die Effekte automatisch.

#### Wie zu realisieren?

* NRF24 nur bedingt geeignet  
(Links geben nur binaeren Status (Nachbar erreichbar ja/nein), Roundtrip-Time von Ping/Pong nicht aussagekraeftig)

## BT Protokoll
Reminder: 9600 baud ~ 1kB/s  
Max. BT Speed: 115200 baud

### APP -> CLIENT

**HEADER**  
 | 4 byte H_PREAMBLE (e.g. String "AJAB", tbd)  
 | 1 byte H_MSG_TYPE  
 | 2 byte H_MSG_LEN (total)  
 | 1 byte H_CRC8 (total)
 | x byte MSG_BODY  
 || SUM: 8 byte + x

MSGTYPES    
0x00 - T_PRESET (predefined parameterizable effects, stored in Arduino)  
0x01 - T_DIRECT (direct control of LEDs - all LEDs same color)  
0x02 - T_SPEED (control the speed of the current active effect)

**MSGTYPE 0x00** - T_PRESET  
MSG_BODY  
 | 1 byte PRESET_ID  
 | x byte PARAMETER (preset dependent)  
 || SUM: 1 byte + x  

* PRESET_ID 0x00 - P_ALL_OFF (Turn off all lights)  
0 byte Parameter
* PRESET_ID 0x01 - P_ALL_ON (Turn on all lights to white)  
0 byte Parameter
* PRESET_ID 0x02 - P_ALL_BLINK (tbd)  
0 byte Parameter
* PRESET_ID 0x03 - P_ALL_RUN (tbd)  
0 byte Parameter
* PRESET_ID 0x04 - P_ALL_RANDOM (tbd)  
0 byte Parameter

**MSGTYPE 0x01** - T_DIRECT  
MSG_BODY  
 | 3 byte COLOR (RGB)  
 || SUM: 3 byte  

**MSGTYPE 0x02** - T_SPEED
MSG_BODY  
 | 1 byte Speed (0-100)  
 || SUM: 1 byte  


### CLIENT -> APP
Heartbeat? Healthstate? SensorData? Version Information?