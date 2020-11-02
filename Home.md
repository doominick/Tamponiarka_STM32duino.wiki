Welcome to the Tamponiarka_STM32duino wiki!

The variables:  
X motor  
-microstepping  
-travel distance in mm (needs soft limit)  
-max speed in mm/s (needs soft limit)  
-acceleration in mm/s2 (needs soft limit)  
Y motor:  
-microstepping  
-travel distance in mm: (needs soft limit)  
--over template:  
---down  
---up (needs soft limit)  
--over detail:  
---up: (needs soft limit)  
----start of X movement (needs soft limit)  
---down  
-max speed in mm/s (needs soft limit)  
-acceleration in mm/s2 (needs soft limit)  

-speed multiplier  

-time between moving up after print and moving back  
-time between moving back and moving down to the template  
-time between moving up from template and moving forward  
-time between moving forward and down to detail (print)  

X axis 200 step/rev, 4microsteps/step, gearing 1:1  
X axis pinion M1, 15T, PD=15mm, 47,124mm/rev (Calculation: Pitch Diameter = Module * Teeth, Travel distannce per revolution = PD * pi) (0,052655mm/pulse)  
Y axis 200 step/rev, 4microsteps/step, gearing 1:1  
Y axis screw 2mm/rev (0,0025mm/pulse)  
