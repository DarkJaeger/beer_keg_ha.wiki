# Calibration Guide

Instructions for performing keg calibration...



Use this card below 



1. Create Keg Calibration Card

type: vertical-stack

cards:

&nbsp; - type: markdown

&nbsp;   content: |

&nbsp;     ## 🍺 Keg Calibration \& Units

&nbsp;     Select a keg, edit values, and save.

&nbsp; - type: entities

&nbsp;   entities:

&nbsp;     - entity: select.keg\_device

&nbsp;       name: Keg ID

&nbsp;     - entity: text.keg\_d00d\_keg\_name

&nbsp;       name: Keg Name

&nbsp;     - entity: number.keg\_d00d\_full\_weight\_kg

&nbsp;       name: Full weight (kg)

&nbsp;     - entity: number.keg\_d00d\_weight\_calibrate

&nbsp;       name: Weight calibrate

&nbsp;     - entity: number.keg\_d00d\_temp\_calibrate\_degc\_2

&nbsp;       name: Temp calibrate (°C)

&nbsp;     - entity: number.beer\_keg\_noise\_deadband\_kg

&nbsp;     - entity: number.beer\_keg\_smoothing\_alpha

&nbsp;     - type: divider

&nbsp;     - entity: select.keg\_weight\_unit

&nbsp;       name: Display weight unit

&nbsp;     - entity: select.keg\_temperature\_unit

&nbsp;       name: Display temperature unit

&nbsp;     - entity: select.keg\_volume\_unit

&nbsp; - type: horizontal-stack

&nbsp;   cards:

&nbsp;     - show\_name: true

&nbsp;       show\_icon: true

&nbsp;       type: button

&nbsp;       name: Save calibration

&nbsp;       icon: mdi:content-save

&nbsp;       tap\_action:

&nbsp;         action: call-service

&nbsp;         service: beer\_keg\_ha.calibrate\_keg

&nbsp;         service\_data:

&nbsp;           id\_entity: select.keg\_device

&nbsp;           name\_entity: text.keg\_d00d\_keg\_name

&nbsp;           full\_weight\_entity: number.keg\_d00d\_full\_weight\_kg

&nbsp;           weight\_calibrate\_entity: number.keg\_d00d\_weight\_calibrate

&nbsp;           temperature\_calibrate\_entity: number.keg\_d00d\_temp\_calibrate\_degc\_2

&nbsp;     - type: button

&nbsp;       name: Apply units

&nbsp;       icon: mdi:tune-vertical

&nbsp;       tap\_action:

&nbsp;         action: call-service

&nbsp;         service: beer\_keg\_ha.set\_display\_units

&nbsp;     - type: button

&nbsp;       name: Refresh

&nbsp;       icon: mdi:refresh

&nbsp;       tap\_action:

&nbsp;         action: call-service

&nbsp;         service: beer\_keg\_ha.refresh\_kegs

2\. Select keg and input values for Full Weight, Weight Cal, Temp Cal

3\. Click save calibration



