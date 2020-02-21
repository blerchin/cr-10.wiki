```
M104 S[first_layer_temperature]
G28 ;Auto Home
G29 ;Level Bed
G1 Z15.0 F6000 ;Move the platform down 15mm
G1 X475 Y475
M109 S[first_layer_temperature]
G92 E0
G1 F30 Z0.2 E5
G1 F300 E8
G1 F30 E18 Z10
G1 Z20 F6000
G1 X400 Y400
G92 E0
```