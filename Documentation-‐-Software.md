# Documentation - Software

## Code structure 

`main.py`: main robot logic
`map.py`: hardcoded map of table and pathfinding algorithm

## Line following algorithm 

### Sensor layout
A few sensor layouts were tested: 

```
# : line sensor 
@ : driving motor/wheel
+ : turning axis

    #  
@-#-#-#-@

# # # #

@------@

  # # 
#     #
@-----@
```

Initially, our design theory was to have a sensor on the midpoint of the turning axis so we always have at least one sensor on the line.
Ultimately, it was more effective to have the sensors far away from the turning axis, so we could react early to turns and be more sensitive to angular deviations from the line. 

(In hindsight, we could have researched optimal sensor placements for line following robots instead of starting from first principles.)
