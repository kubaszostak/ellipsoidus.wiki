### Geodesic geometry types

Ellipsoidus uses custom geometry types:
* **GeodesicLineSegment** which is definied by attributes
  * StartPoint
  * EndPoint
  * StartAzimuth
  * EndAzimuth
  * Length 
* **GeodesicLineOffset** which is definied by attributes
  * ReferenceLine (GeodesicLineSegment)
  * OffsetDistance
* **GeodesicArc** which is definied by attributes
  * CenterPoint
  * Radius
  * StartAzimuth
  * EndAzimuth

They provide calculation precision better than 1 mm. 
  
### ﻿Generating offset line
First, Ellipsoidus generates offset lines. 
* If angle between lines is lower than 180 degrees then offset lines cutting 
themselves and that part which  is closest to base line is mark as 'cut-out'
* If angle between lines is greater than 180 degrees additional GeodesicArc segment is added

Then Ellipsoidus check for lines and arcs that both StartPoint and EndPoint are 
closer than specified offset distance (eg. 22224 m). If this check pass then whole Line or Arc 
segment is marked as 'cut-out'.

Finally Ellipsoidus cutes together all Lines and Arcs that left. All cutted parts which
are close to baseline are makred as 'cut-out'. All other lines produce finall 
offset line.
  
  
[[images/arc-densify-0.png]]

### Exporting offset line
Exporting offset as original precision (1 mm) can cause thousands 
of densify points. If precision at 0.5 m level is enought then 
densify points can be reduced to hundreds. But even though every 
exported point is precisley located at specyfied offset distance (e.g. 22224 m). 
Setting max deviation to 0.5 m means that this aberration may happen **only 
between** exported points.
[[images/arc-densify.gif]]