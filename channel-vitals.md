
### channel: vitals

The vitals channel is concerned with system "vital signs" such as the amount of memory and disk, available and in use.

The vitals channel is extensible in two ways.  Additional vital signs may be added (statically) via Eclipse extension points and Java code or (dynamically) by POST-ing JSON data structures.

To POST dynamic vital sign data (including sensor data, or other arbitrary time series data):

    POST to /fold/vitals

    { "Vitals_id":"myDataSource", "temp":94.7, "humi":33, "whatever":"meh" }

Optionally, the `Vitals_checkTime` key may be included with a `long` value in the same time format as `System.currentTimeMillis()`.  If this value is passed, it will be used as the timestamp associated with the other posted data, otherwise the vitals channel will use the time that the POST is received.

Additional metadata should be posted (once is enough, repost to update) to describe the data stream.  The `Vitals_id` connects a data stream to the metadata describing it.

    POST to /fold/vitals/defs
    
    { "Vitals_id":"myDataSource",
      "Vitals": {
        "temp":{"datatype":"double","units":"F","name":"Temperature"},
        "humi":{"datatype":"long","units":"percent","name":"Humidity"},
        "whatever":{"datatype":"string","units":"magic","name":"nevermind"}
      }
    }
