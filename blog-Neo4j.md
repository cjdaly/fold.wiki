#### Using Neo4j as an IoT data store on Raspberry Pi class hardware

Last weekend a big wind and rain storm rolled through northwestern Oregon, where I live.   Normally I don't pay much attention to the barometer, but I was writing this blog post and noticed one of my Internet Things had captured the onset of the storm in the early morning hours of Saturday the 29th of August, 2015.

![barometer](images/rockSensors/rockBarometer.png)

Below is another snapshot of data from the day after the storm.  In the summer, when the air conditioner kicks on, I see sawtooth patterns like this as the AC drives the temperature down and then it drifts slowly upward.  The Thing that captured this data is several rooms distant from the thermostat that controls the AC and I think this somehow explains the descending pattern of peaks and valleys in the late afternoon.

![barometer](images/rockSensors/rockTemperature1.png)

All of the data used to generate these charts was captured and stored in Neo4j running on Raspberry Pi 2 and similar (ARM7) hardware in my house.

![time tree](images/rockSensors/rockSensorTimeTree.png)

![Things](images/rockSensors/Show2-barometer.jpg)
