# Ultrasonic Sensor Mounting Bracket

![Ultrasonic Sensor Bracket](images/isometric.png)

## Project Overview

A compact L-shaped mounting bracket designed in Autodesk Fusion for an HC-SR04-style ultrasonic distance sensor. The bracket provides a mounting surface for the sensor and two clearance holes for securing it to a robotic platform.

## Design Specifications

| Parameter | Dimension |
|---|---|
| Width | 45 mm |
| Height | 20 mm |
| Depth | 15 mm |
| Front plate thickness | 2 mm |
| Base thickness | 1.6 mm |
| Sensor opening diameter | 16.5 mm (approx.)|
| Sensor center spacing | 26 mm |
| Mounting hole diameter | 3.3 mm |

## Component Reference


![HC-SR04 Ultrasonic Sensor](images/hcsr04.png)

**Component:** HC-SR04 Ultrasonic Distance Sensor

**Documentation:** [HCSR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)


## Engineering Drawing

![Engineering Drawing](images/engineering-drawing.svg)

[Download Engineering Drawing (PDF)](drawings/engineering-drawing.pdf)

## Design Skills Practiced

- Parametric CAD modeling
- Sketch dimensioning and constraints
- Solid body extrusion
- Boolean join and cut operations
- Sketch plane selection
- Mechanical mounting design
- Dimensional measurement using digital calipers
- Engineering documentation

## CAD Files

- [Autodesk Fusion Design](cad/ultrasonic_sensor_bracket.f3d)
- [STEP Model](cad/ultrasonic_sensor_bracket.step)
- [STL Model](cad/ultrasonic_sensor_bracket.stl)

## Lessons Learned

This project helped me understand how sketch planes, reference geometry, and extrusion operations work together when designing mechanical components. One challenge was correctly positioning the sensor openings on the vertical mounting surface. Resolving this issue reinforced the importance of selecting the appropriate sketch plane and understanding the relationship between adjoining surfaces.

## Future Improvements

- Validate dimensions against the physical ultrasonic sensor.
- Evaluate structural strength through physical testing.
- Add adjustable mounting features if necessary.

## Tools Used

- Autodesk Fusion
- Digital Caliper

## Project Status

CAD design completed. Physical fitment and manufacturing validation pending.