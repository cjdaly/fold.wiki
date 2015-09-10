_This is the draft for the [Neo4j Blog post](http://neo4j.com/blog/neo4j-on-raspberry-pi/)._

#### Using Neo4j as an IoT data store on Raspberry Pi class hardware

Last weekend a big wind and rain storm rolled through northwestern Oregon, where I live.   Normally I don't pay much attention to the barometer, but I was writing this blog post and noticed one of my Internet Things had captured the onset of the storm in the early morning hours of Saturday the 29th of August, 2015.

![barometer](images/rockSensors/rockBarometer.png)

Below is another snapshot of data from the day after the storm.  In the summer, when the air conditioner kicks on, I see sawtooth patterns like this as the AC drives the temperature down and then it drifts slowly upward.  The Thing that captured this data is several rooms distant from the thermostat that controls the AC and I think this somehow explains the descending pattern of peaks and valleys in the late afternoon.

![temperature](images/rockSensors/rockTemperature1.png)

All of the data used to generate these charts was captured and stored in Neo4j running on Raspberry Pi 2 and similar (ARM7) hardware in my house.

...

A little over a year ago, I met Michael Hunger at OSCON 2014 and chatted about my [IoT](https://github.com/cjdaly/napkin/wiki/Server-with-serial-client-bone2-cerbee1) [experiments](https://github.com/cjdaly/napkin/wiki/Server-with-serial-client-bone3-cerb3) with Neo4j.  He encouraged me to write a guest post on the Neo4j blog.  Now, after a complete rewrite of my IoT hub software, I am finally writing this blog. :-)

![Things](images/rockSensors/Show2-barometer.jpg)

My new project, [fold](https://github.com/cjdaly/fold), is meant to explore an IoT counter-trend which I call 'LAN-centric IoT'.  The primary trend (in my estimation) is Cloud-centric IoT, where devices are managed by cloud services.  LAN-centric IoT assumes a handful of Raspberry Pis on a LAN can act as a sort of home-scale cloud, keeping most of the networking and data local.  The charts above and the graph visualization below were generated on the Raspberry Pi class machines (by fold invoking gnuplot and graphviz sub-processes) instead of passing the data to something like Google charts (a great service, but Cloud-centric).

I recently joined several [Neo4j slack](https://neo4j-users.slack.com) groups and noticed discussion about [time trees](http://graphaware.com/neo4j/2014/08/20/graphaware-neo4j-timetree.html).  Fold uses a variant of the time tree to organize IoT sensor data as well as other events relevant to the Thing running fold.  The diagram below shows how fold maps time from years down to minutes.  Nodes representing sensor data events link to the minute they happened in.  The sensor data nodes store an event time in milliseconds, which allows for showing the order of events that occurred in the same minute.

![time tree](images/rockSensors/rockSensorTimeTree.png)

Fold is very alpha-quality at this point.  It is a hobby project that I work on as time permits and as [Things](https://github.com/cjdaly/GuitarThing) accumulate in my house.  I think other Neo4j users might be interested in fold if you are exploring IoT (got rPi2?) and especially if you know Java and Eclipse.  It is easy to [extend fold](https://github.com/cjdaly/fold/wiki/fold-development) by creating a plugin with the fold [channel](https://github.com/cjdaly/fold/wiki/fold-channel-guide) extension-point.

Thanks to Bryce for working with me on this guest blog submission!  I will watch the [share-your-project](https://neo4j-users.slack.com/messages/share-your-project/) Slack channel and try to answer questions anyone has about fold.

##### About Chris Daly, IoT Hobbyist

[Chris Daly](https://github.com/cjdaly) lives near Portland, Oregon and works by day as a software engineer.  For the last several years he has pursued a hobby of [building](https://github.com/cjdaly/ShipsAtSea/wiki/Concept-and-Construction) and programming unique Internet [Things](https://github.com/cjdaly/GuitarThing).
