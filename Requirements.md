# These are the requirements for the project

<table>
  <tr>
    <th>Context</th>
    <th>ID</th>
    <th>Requirement Description</th>
  </tr>
  <tr>
    <td rowspan="4">Object Detection</td>
    <td>OD1</td>
    <td>The Object Detection has to be performed in Real Time</td>
  </tr>
  <tr>
    <td>OD1.1</td>
    <td>A live video has to be an option for Input</td>
  </tr>
  <tr>
    <td>OD2</td>
    <td>The program shall only detect one instance of an object once</td>
  </tr>
  <tr>
    <td>OD3</td>
    <td>The User has to be able to choose between different Models, <br>depending on his systems performance</td>
  </tr>
  <tr>
    <td rowspan="3">GPS + Time</td>
    <td>G1</td>
    <td>A detected Object shall be saved with the current GPS-Position <br>of the system</td>
  </tr>
  <tr>
    <td>G1.1</td>
    <td>The GPS-Position has to be at least accurate to 4 decimal places</td>
  </tr>
  <tr>
    <td>G2</td>
    <td>A detected Object shall be saved with the current Timestamp of the system</td>
  </tr>
  <tr>
    <td rowspan="5">General</td>
    <td>R1</td>
    <td>The Positions of detected objects shall be displayed on a map</td>
  </tr>
  <tr>
    <td>R2</td>
    <td>The user has to have access to the raw detection-data</td>
  </tr>
  <tr>
    <td>R3</td>
    <td>A live video has to be an available output</td>
  </tr>
  <tr>
    <td>R3.1</td>
    <td>Detected objects have to be marked in the video output</td>
  </tr>
  <tr>
    <td>R3.2</td>
    <td>The live video has to be above 20 frames per second</td>
  </tr>
  <tr>
    <td>Safety</td>
    <td>S1</td>
    <td>The user has to warned if Object Detection is not working</td>
  </tr>
</table>