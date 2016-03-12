Welcome to the ECE387 Midterm wiki!         

       
                                **ECE387 Midterm Project_Heart Rate Monitor**

In this project, we’ll connect the AD8232 Breakout to an Arduino microcontroller. We will build a simple cardiac monitor that will allow you to measure the electrical activity of the heart in real time.

The AD 8232 is a little chip, distributed by SparkFun Electronics used to measure electric activity of the heart. The electric activity can be charted as an Electrocardiogram(ECG). Electric signals of the heart are measured with 3 sensor pads.

Here is some features about AD 8232:

![](https://cdn.sparkfun.com//assets/parts/9/3/4/4/12650-02.jpg)

 -Operating Voltage - 3.3V  
                                                                                                
 -Analog Output

 -Leads-Off Detection

 -Shutdown Pin(not used)

 -LED Indicator

 -3.5mm Jack for Biomedical Pad Connection

The AD8232 Heart Rate Monitor breaks out nine connections from the IC. It provides essential pins for operating this monitor with Arduino. GND, 3.3V power supply, analog output, Lo-, Lo+, SDN. And RA, LA and RL are used to connect with the sensor cable. And for each measurement, Bio-medical Sensor Pads are need to snap on the leads at begin. Because the closer to the heart the pads, the better the measurement. 

The Sensor Cables are already color coded to help identify proper placement, here is the sensor cables figure and the place sensor cables need to stick to:

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/2/5/0/body.png)![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcS7wupuhTiEgXcRH8rke602aTaJrwSCQIqZRBcbINhEVUhFRIX_)
RA=Right Arm(Black cable), LA=Left Arm(Blue cable), RL=Right Leg(Red cable)

Here is the real time heart rate display by using Processing Sketch:

![](https://liangb2.files.wordpress.com/2016/03/qqe59bbee7898720160311232317.png?w=611)

Circuit Diagram:

![](https://liangb2.files.wordpress.com/2016/03/img_61201.jpg?w=680)

Cost:

- Arduino UNO R3 - $20.88(Amazon Prime)
- AD8232 Single Lead Board - $19.95(SparkFun)
- Sensor Cable-Electrode Pads - $4.95
- Biomedical Sensor Pad(10 pack) - $7.95

Total = $53.73

DEMO VIDEO:

https://www.youtube.com/watch?v=UHdx1gOEXuY

References/Citations:

"AD8232 Heart Rate Monitor Hookup Guide." Learn at
SparkFun Electronics. N.p., n.d. Web. 15 Feb. 2016.
<https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide?_ga=1.7566770.1617584708.1456118187>

[Image]       Available   at: 
https://www.sparkfun.com/products/12650/ [Accessed 6 March, 2016]

http://www.analog.com/cn/products/application-specific/medical/ecg/ad8232.html#product-evaluationkit




