What are the parameters
=========================================
Here all the options on the gazebo plugin will be descripted, line by line:
```xml
<gazebo reference="car_sonar/test_link">
    <sensor name='FLSonar' type='camera'>
        <plugin name="SonarVisual" filename="libFowardLookingGazeboSonar.so" >
            <topic>car_sonar/FLSonar</topic>
            <debug>1</debug>
            <link_reference>car_sonar/test_link</link_reference>
            <horizontal_fov>${pi/2}</horizontal_fov>
            <vfov>${pi/4}</vfov>
            <bin_count>720</bin_count>
            <beam_count>720</beam_count>
            <image>
                <width>720</width>
                <height>720</height>
                <format>R32G32B32</format>
            </image>
            <clip>
                <near>0.1</near>
                <far>5</far>
            </clip>
            <noise>
                <type>gaussian</type>
                <mean>0.0</mean>
                <stddev>0.1</stddev>
            </noise>
        </plugin>  
    </sensor>  
</gazebo>
```
- `<gazebo reference="car_sonar/test_link">`

Here we hava a line always used when inserting a sensor on a link, in this case the senor is inserted on the car_sonar/test_link

- `<sensor name='FLSonar' type='camera'>`

The sensor type here is always camera

- `<topic>car_sonar/FLSonar</topic>`

The name of the output topic for ROS

- `<debug>1</debug>`
  
  This is a debug flag, if you want to output debug values, on this case the shader image and the link where the sonar is attached you set this flag

- `<link_reference>car_sonar/test_link</link_reference>`
  
  Here is a **important** part, even if you set the link correct on gazebo reference, here is where you need to insert the correct name of the link that the sonar will be attached to.

- `<horizontal_fov>${pi/2}</horizontal_fov>`
  
  Horizontal field of fiew of the sonar

- `<vfov>${pi/4}</vfov>`
  
  Vertical field of view of the sonar

- `<bin_count>720</bin_count>`
  
  Number of bins, which is the "distance" precison of the sonar

- `<beam_count>720</beam_count>`
  
  Number of beams, that are distributed evenly on the field of view.

- `<image>`
  
  Image element, that define the _shader_ image output

- `<width>720</width>`
  
  The resolution of the shader image on the horizontal,if you increase this value, the resolution will be bigger, but the sampling frequency will be lower.

- `<height>720</height>`
  The resolution of the shader image on the vertical,if you increase this value, the resolution will be bigger, but the sampling frequency will be lower.

- `<format>R32G32B32</format>`
  Useless

- `</image>`
  
  Close image element.

- `<clip>`
  
  start of clip element

- `<near>0.1</near>`
  
  Near field of the sonar, below this nothing will be detectd.

- `<far>5</far>`
  
  Far field of the sonar, bigger the this, nothing will be detected

- `<noise>`
  
  Not implemented yet

- The closer tags of the elements
