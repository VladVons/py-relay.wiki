The main application file **py-relay.json** is located in the certain profile directory. 
The default directory is "Plugin/Profile/Default", but can be changed to any other location with command line option (-p, --Profile).

py-relay.json is a native [JSON](https://en.wikipedia.org/wiki/JSON) file format that contains all programm logic, devices and algorithms to be parsed and consist of sections.
Each section is an array of instructions to be executed by programm.

<pre>
{
    "Run":{
        "Start":[
            {"Enable":true,   "ClassRef":"GroupOnStart"}
        ],
        "Loop":[
            {"Enable":true,  "ClassRef":"Sleep_1"},
            {"Enable":false, "ClassRef":"GroupRaspi"},
            {"Enable":false,  "ClassRef":"Sensor_CPU_Temp"},
            {"Enable":false,  "ClassRef":"SensorUptimeSys"}
        ],
        "Finish":[
            {"Enable":false,   "ClassRef":"GroupOnFinish"}
        ]
    },
   "Include":[
        {"Enable":true,  "File":"IncDefault.json"},
        {"Enable":true,  "File":"IncClassGroup.json"},
        {"Enable":false, "File":"IncClassSolar.json"},
        {"Enable":true,  "File":"IncClassRelay.json"},
        {"Enable":true,  "File":"IncClassRasPi.json"}
    ],
    "Action":[
        {"OnValue": {"Enable":true,  "ClassRef":"GroupOnValue"}},
        {"OnError": {"Enable":true,  "ClassRef":"WriteLogErr"}},
        {"OnRange": {"Enable":true,  "ClassRef":"WriteLogErr"}}
    ],
    "Default":[

    ],
    "Class":[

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
