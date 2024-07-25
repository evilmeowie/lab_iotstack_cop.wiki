## Introduction to Node-RED
Before starting recreating and analyzing the pump code the user need to get to get familiar with Node-RED and set it up. To get started with Node-RED it would be helpful to watch introductory YouTube videos from this playlist:

[Node-RED Tutorials](https://www.youtube.com/playlist?list=PLKYvTRORAnx6a9tETvF95o35mykuysuOw)

To set up your computer for working with lab_iotstack follow the guide on the README.md

### Guide for the pump code

### LabJack Nodes:
  - Configures the LabJack T4 device for analog and digital I/O.
  - Includes setup for specific channels and data acquisition settings.

### Function Nodes:
  - Contains custom JavaScript to process data, manage control logic, and handle communication.

### Inject Nodes:
  - Used to initiate actions or provide input data at specified intervals.
  - Example: inject a timestamp every minute.

### Debug Nodes:
  - Used for logging and displaying data for debugging purposes.
  - Example: output data to the debug sidebar.

### UI Components
### Dashboard Nodes:
  - Create a web-based UI for monitoring and controlling the pump.
  - Includes buttons, sliders, and charts.


### Switch Node:

- Controls the flow based on the boolean conditional statements.

```
{
  "id": "e6cfb0c59c1b5e2c",//
  "type": "ui_switch",//node type
  "label": "switch",
  "passthru": true,//When true, allows the message to pass through the node.
  "onvalue": "true",//the value sent when the switch is turned on (true).
  "offvalue": "false", //the value sent when the switch is turned off (false).
  "x": 110,
  "y": 280,
  "wires": [
      ["562efe3dc724ea66", 
       "630c5c4a26356927"]
  ]
//wires is an array of the nodes to which output is connected
}
```


## Convert two Modbus registers into a floating-point number and vice versa

In Modbus, communication data is usually stored in 16-bit registers, but for some sensor readings or control values it is stored in a 32-bit floating-point number. We need to convert between these formats to accurately interpret the data.

In the 'pump code' floating-point numbers are split into two 16-bit registers. The code snippet provided below is used for combining these registers into a single 32-bit floating-point number

`var val32 = new Uint32Array([freq]);//let's initialize a 32-bit integer array with one element
var val16 = new Uint16Array(val32.buffer);//a 16-bit integer array - val16 shares the same buffer as val32.
val16[0] = msg.payload[0];//assigns values to the 16-bit array
val16[1] = msg.payload[1];
var floatVal = val32[0];
msg.payload = floatVal;
return msg;
//combined 32-bit value is stored as a float`

## Parse an array of registers (to an array of floats)
When dealing with multiple sensor readings or control values data are received as an array of registers. Parsing the array into floats allows it to work with the sensor values directly.

Below will be provided a code example from the "pump code" that converts a single 32-bit integer into two 16-bit values, which is suitable for writing to Modbus registers.

```
var val32 = new Uint32Array([msg.payload]);
var val16 = new Uint16Array(val32.buffer);

msg.payload = {
    value: [val16[1], val16[0]],
    'fc': 16,
    'unitid': 1,
    'address': 44012,
    'quantity': 2
}
return msg;"
```

Then we will branch out to other devices like serial power supplies