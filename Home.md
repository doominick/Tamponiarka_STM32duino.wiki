Welcome to the Tamponiarka_STM32duino wiki!

The variables:
X motor
-microstepping
-travel distance in pulses (needs soft limit considering microstepping)
-max speed (needs soft limit considering microstepping)
-acceleration (needs soft limit considering microstepping)
Y motor:
-microstepping
-travel distance in pulses: (needs soft limit considering microstepping)
--over template:
---down
---up (needs soft limit considering microstepping)
--over detail:
---up: (needs soft limit considering microstepping)
----start of X movement (needs soft limit considering microstepping)
---down
-max speed (needs soft limit considering microstepping)
-acceleration (needs soft limit considering microstepping)

-speed multiplier

-time between moving up after print and moving back
-time between moving back and moving down to the template
-time between moving up from template and moving forward
-time between moving forward and down to detail (print)
