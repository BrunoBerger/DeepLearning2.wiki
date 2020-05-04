## This is the current concept for this project:

### Object Detection:
The Object Detection will be done through a webcam, generating live video.

The user will be able to choose between differrent models for detection, depending on the available. <br/>
This is important because different models require vastly more performance, while also delivering greatly increased detection-quality.

Currently being implemented are models of YOLO, and SSD <br/>
https://pjreddie.com/darknet/yolo/https://pjreddie.com/darknet/yolo/ <br/>
https://github.com/weiliu89/caffe/tree/ssd

<img src=https://user-images.githubusercontent.com/43641701/80996799-b42b2900-8e40-11ea-91f9-cb86dff672c0.png width="400"/> <br/>
Performance-Comparison between popular  models

***
### GPS 
For the GPS-data of the detected objects, I will only use a semi-random silumation to get data.

This is something that could be made with a real [GPS-module][GPS] in a later project, where this program gets onto mobile hardware

***
### Visualisation
The user will, through the UI, be able to display the detected objects on a map and save the image.

The style will be similar to this: <br/>
<img src=https://miro.medium.com/max/1108/1*1Hbbt5iP5wMYPt1v2dgWBQ.png width="400"/>

***
### Export 
The user can export the gatherd data as a file.
A possible file type could be [.csv][CSV]

#
<sub><sup>Concept may change in the future ;)</sup></sub>

[CSV]: https://tools.ietf.org/html/rfc4180.html
[GPS]: https://www.u-blox.com/en/product/neo-6-series?lang=de
