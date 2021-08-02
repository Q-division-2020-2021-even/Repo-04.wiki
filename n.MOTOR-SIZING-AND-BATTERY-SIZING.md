## MOTOR SIZING 
### DC motor
| Sl.no| Mass | Radius |
|------|------|--------|
|1.| 0.oo5*2 kg | 19.125 cm |

Total mass on the DC motor = 0.01 kg
Torque = Mass * Radius
       = 0.01 kg * 19.125 cm
       = 0.1925 kg-cm

For the above torque the rated RPM at 12V would be , 500rpm

### Servo motor
| Sl.no| Mass | Radius |
|------|------|--------|
|1.| 2.763 |1.1 |

Total mass on the Servo motor = 2.763
Torque = Mass * Radius 
       = 2.763* 1.1
       = 3.0393 kg-cm

For the above torque the rated RPM at 12V would be , 60rpm



## BATTERY SIZING
|Sl no| Components     |Capacity   | Quantity| Total Capacity|
|-----|---------------|-----------|--------|--------------|
|1    |Arduino UNO    |5V,100mA   |1       |100 mA        |
|2    |DC Motor       |12V,300mA  |2       |600 mA        |
|3    |Servo motor    |5V,650mA   |1       |650 mA        |
|4    |LED            |5V, 30mA   |2       |60mA          |
|5    |PIR sensor     |5V, 50mA   |1       |50 mA         |
|6    |Push button    |5V, 50mA   |5       |250 mA        |
|7    |Buzzer         |12V, 20mA  |1       |20 mA         |


#  Total Rating
|Voltage rating|Current rating|
|--------------|--------------|
|12V           |620mA         |
|5V            |1110mA        |


# Total Rating using factor of safety

###  FOS = 1.2

|Voltage rating|current rating|
|--------------|--------------|
|12V           | 744mA        |
|5V            |1332mA        |

 
###  Total current drawn = 2076mA
###  For time = 2hrs
###  For 5V:
### Battery required = current drawn* time
###                  = 1332*2
###                  = 2664mAh
 
###  For 12V:
### Battery required = current drawn* time
###                  = 744*2
###                  = 1488mAh

###  Total battery req = 2664 + 1488
###                    = 4152mAh

## Battery capacity req for 5-12V is equal to 4.15 Ah
## Therefore we require a battery of 4152 mAh( 4.15Ah), 12V baterry to run bot for 2hrs continously.
