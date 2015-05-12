### Generating offset line
First, Ellipsoidus generates offset lines. 
* If angle between lines is lower than 180 degrees then offset lines cutting 
themselves and that part which  is closest to base line is mark as 'cut-out'
* If angle between lines is greater than 180 degrees additional GeodesicArc segment is added

Then Ellipsoidus check for lines and arcs that StartPoint and EndPoint are 
closer than specified offset distance (eg. 22224 m) then whole Line or Arc 
segment is marked as 'cut-out'.

Finally Ellipsoidus cutes all all Lines and Arcs that left and that parts which
are close to baseline are makred as 'cut-out'. All other lines produce finall 
offset line.
  
Ellipsoidus generates offset lines by creating straight planar line segments 
that deviate from geodesic line less than 1 mm. It means that 
GeodesicLines and GeodesicOffsetLines are densified to about 200 m segments 
and GeodesicArcs are densified to about 3 m segments at 22.224 km offset.
  
[[images/arc-densify-0.png]]

### Exporting offset line
Exporting offset results as original precision (1 mm) can cause thousands 
of densify points. If precision at 0.5 m level is enought then 
densify points can be reduced to hundreds. But even though every 
exported point is precisley located at specyfied offset distance (e.g. 22224 m). 
Setting max deviation to 0.5 m means that aberration can happen **only 
between** exported points.
[[images/arc-densify.gif]]