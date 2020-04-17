These are a few project from other people, with a similar goal as mine.
***
1. Sign Cartography <a name="geoai"></a>

In 2019 David Yu and Hayley Miller took a look at how to automaticly 
detect and categorise road features.

They used existing videos and images from Mobile Mapping Systems[MMS], 
like Google Street View or Open Street Map,
to detect signs on roads.

<img src=https://miro.medium.com/max/2000/1*c3_VrAcMiaZplka4KRHgcQ.png alt="drawing" width="550"/>

This could be a cost-effective way to do asset-management or damage-assessment.

The main difference is of course the lack of real-time operation.
But the methods used to enhance the sign detection could also be applied in a project like mine.

https://medium.com/geoai/road-feature-detection-geotagging-600ea03f9a8

***
2. Geotagging of Objects from Street View Imagery <a name="automaticDiscovery"></a>

The researchers Vladimir A. Krylov, Eamonn Kenny and Rozenn Dahyot of the Trinity College in Dublin
had a similar project.

They put a large focus on calculating the exact position of a detected object, 
by using images from different angles.
Their triangulation method achieved higher precision than the usual method.

<img src=https://storage.googleapis.com/groundai-web-prod/media/users/user_14/project_7093/images/images/rathM6.png alt="drawing" width="600"/>

This is again not in real time, but nonetheless potentially usefull for real-time-operation.

https://www.groundai.com/project/automatic-discovery-and-geotagging-of-objects-from-street-view-imagery/

***
3. Detection and tracking using a drone <a name="UAV"></a>

The researchers from Wuhan University tried to mitigate the problems that arise when doing object-detection from afar.

<img src=https://www.researchgate.net/publication/334551727/figure/fig7/AS:782177398714371@1563497032368/Some-small-vehicle-detection-results-using-YOLOv3.png width="600"/>

https://www.researchgate.net/publication/334551727_Detection_Tracking_and_Geolocation_of_Moving_Vehicle_from_UAV_Using_Monocular_Camera

***
4. Conclusion <a name="conq"></a>

Most projects that I came across used the YOLOv3-model and used pyhton as their language