The main application file **py-relay.json** is located in the certain profile directory. 
The default directory is "Plugin/Profile/Default", but can be changed to any other location with command line option (-p, --Profile).

py-relay.json is a native [JSON](https://en.wikipedia.org/wiki/JSON) file format that contains all programm logic, devices and algorithms to be parsed and consist of sections.
Each section is an array of instructions to be executed by programm.

<pre>
{
    "Run":{
        "Start":[
            {"Enable":true,   "ClassRef":"SensorUptimeSys"}
        ],
        "Loop":[
            {"Enable":true,  "ClassRef":"Sleep_1"},
            {"Enable":true,  "ClassRef":"Sensor_CPU_Temp"}
        ],
        "Finish":[
            {"Enable":true,   "ClassRef":"SensorUptimeApp"}
        ]
    },
   "Include":[

    ],
    "Action":[
        {"OnValue": {"Enable":true,  "ClassRef":"GroupOnValue"}}
    ],
    "Default":[

    ],
    "Class":[
        {
            "Class":"TControlSleep",
            "Alias":"Sleep_1",
            "Parameter":{"Time":1}
        },
        {
            "Class":"TDeviceGroup",
            "Alias":"GroupOnValue",
            "Checks": [
                {"Enable":true,  "Always":"xASetValue('$WriteConsole')"},
                {"Enable":false, "Always":"xASetValue('$MQTT')"}
            ]
        },
        {
            "Class":"TControlWriteConsole",
            "Alias":"WriteConsole"
        },
        {
            "Class":"TSensorUptimeApp",
            "Alias":"SensorUptimeApp",
            "Parameter":{"Unit":"S"}
        },
        {
            "Class":"TSensorUptimeSys",
            "Alias":"SensorUptimeSys",
            "Parameter":{"Unit":"S"}
        },
        {
            "Class":"TSensorFile_CPU_Temp",
            "Alias":"Sensor_CPU_Temp"
        },
        {
            "Class":"TControlMQTT",
            "Alias":"MQTT",
            "Parameter": {"Host": "YourHostName", "Topic": "YourTopicName"}
        } 
    ]
}
</pre>

#### Run

* #### Start 
Executes this section once when programm starts   

* #### Loop
Executes this section permanently in loop till proramm is running    

* #### Finish
Executes this section once when proramm is finished or terminated by user    

#### Include
List of other JSON files that project should include.

### Action

### Default

### Class
