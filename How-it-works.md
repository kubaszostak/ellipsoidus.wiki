### Generating offset line
Ellipsoidus generates offset by creating straight planar line segments 
that deviate from geodesic line less than 1 mm. It means that 
GeodesicLines and GeodesicOffsetLines are densified to about 200m segments 
and GeodesicArcs are densified to about 3m segments at 22.224km offset.
  
[[images/arc-densify-0.png]]

### Exporting offset line
Exporting offset results as original precision (1mm) can couse thousands 
of densify points. If precision at 0.5 m level is enought then 
densify points can be reduced to hundreds. But even though every 
exported point is precisley at specyfied offset distance (e.g. 22224 m). 
Setting max deviation to 0.5 m means that difference can happen **only 
between** exported points.
[[images/arc-densify.gif]]