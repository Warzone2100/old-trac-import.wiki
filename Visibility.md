Visibility in Warzone is actually quite complex. However, this complexity was not utilized very well in the published version. It seems obvious, though, that they planned an expansion or a future new version that would have more complicated visibility rules. Each droid and structure in the game has built-in sensor with range and power that it uses to look for other game objects with. Each object also has a calculated ECM value, which stands for Electronic Counter Measures. ECM reduces the ability of enemy sensors to detect you. In the published version, ECM was unused.

In the original code, there are commented out references to two kinds of detection - visual and sensor. The visual detection is simply by distance, within a certain distance an object can detect another always, since it is within visual range. Outside this distance ECM works to reduce the detection range of a sensor.

It would be nice to be able to support evasion of both kinds of detection. In the game, we can look at all kinds of electromagnetic (EM) wave based detection as one - technology at this point in time should allow all combat units to see into different EM wavelengths, including infrared and ultraviolet. The only other kind of detection would be sound wave based, which would be an interesting game play mechanic. A scavenger faction could have motion sensors, ships could have sonars, and so on. Although sonic detection is added to the tables below, it is not planned for inclusion any time soon. It is only added for completeness at this time.

Types of detectors:

{| class="wikitable"
|-
! 
! Active
! Passive
|-
| EM
| Radar
| Visual
|-
| Sonic
| Sonar
| Motion sensor
|}

We should happily ignore the possibility of using active sound wave detection against ground based targets. Although bats do it, it is not efficient unless it is pitch dark (which would be dull to play in), and there is no need for this as a game play mechanic. 

To this corresponds the following anti-detector technology keywords:

{| class="wikitable"
|-
! 
! Active
! Passive
|-
| EM
| Stealth
| Camouflage
|-
| Sonic
| N/A
| Silent
|}

Again, there may be ways to hide against sonar, but it is unlikely that we want that complication added.

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
