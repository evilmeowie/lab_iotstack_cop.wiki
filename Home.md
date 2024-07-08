
# Primer on Modbus and ModbusTCP
Modbus is a legacy communication standard, developed in 1979, that is still widely used today by microcontroller systems. The standard has "servers" serve Modbus requests to "clients" that want the data. In that case, the instruments are the "servers" and the computer running NodeRed is the "client". We prefer to use ethernet devices on a private network to connect servers/instruments to the clients/NodeRed. It may be confusing since we often run NodeRed on a "server" which does lots of other "server" things like run NodeRed and other services, runs dhcpd and firewall, and acts as a gateway to the internet.

# About Modbus
Modbus has two different types of native data. Either bits or registers.

## Bits
Bits are binary 0 or 1.

## Registers
Registers are 16-bit numbers that can be used to represent the data like voltage, temperatures, etc.

## About Data Types
Often the data being served over modbus is something more complex than a 16bit register and needs to be interpreted. In theory, 16bit can represent 
 (0-65539) unique values. There are many data types that can be interpreted from that, however in many cases, the data represented needs more precision than 16bit, and multiple registers are used to save one data value, for example, a voltage or temperature. It is most common to refer to them as their [C-data-types](https://en.wikipedia.org/wiki/C_data_types), here are the most common data types used:

* Uint16: 0 to 65539 (16-bit unsigned integer)
* Int16: -32767 to 32767 (16-bit signed integer)
* Uint32: 0 to 4294967295 (32-bit unsigned integer)
* Int32: -2147483648 to 2147483647 (32-bit signed integer)
* Int64: -9 223 372 036 854 775 808 to 9 223 372 036 854 775 807 (64-bit signed integer)
* Uint64: 0 to 18 446 744 073 709 600 000 (64-bit unsigned integer0
* float32: -3.4028E+38 to 3.4028E+38 (32-bit floating point number)
* ASCII: 8-bit alphanumeric character
* BITMAP: 16-bit field

It is also important to realize that many microcontrollers such as the LabJack T4 also represent data differently than most modern computers, owing to the different (and more limited) architecture and processor instruction set. This difference is called [Endianness](https://en.wikipedia.org/wiki/Endianness). It is important to take into account the Modbus server's endianness to properly interpret the data.

## Address Ranges
Addresses can be 1-indexed or 0-indexed, impacting how they are documented. Traditional Modbus addressing uses a five-digit format where the first digit is a prefix indicating the memory area: 0 for writable coils, 1 for read-only discrete inputs, 3 for read-only input registers, and 4 for writable holding registers. The leading 0, 1, 3, and 4 are prefixes, not treated as numbers.
* Coils: 0
* Discrete Inputs: 1
* Input Registers: 3
* Holding Registers: 4

For all new implementations use 6-digit addressing with leading zeros for clarity. If all 65,536 registers are in use, the range from 400,001 to 465,536 must be used. If only a few registers are used, it's common to use the range 4,001 through 4,999.

## Object's types
Modbus uses coils, discrete inputs, holding registers, and input registers. 
* Coils: use boolean data types, allowing the client device to read and write, while the server device can also perform read and write operations.
* Discrete Inputs: use boolean data types and allow the client device to read-only, while the server device can perform read and write operations.
* Holding Registers: use unsigned word data types, allowing the client device to read and write, while the server device can also perform read and write operations.
* Input Registers: use unsigned word data types and allow the client device to read-only, while the server device can perform read and write operations.

## Modbus Frame

Protocol Data Unit (PDU): Defines the format, data concepts, function codes, and behaviors for accessing data. The PDU consists of a function code followed by related data.

Application Data Unit (ADU): Modbus's expansion into TCP/IP and UDP necessitated separating the core PDU from the network layer, resulting in the ADU.


## Modbus Protocols
* Modbus RTU: Remote Terminal Unit is a compact, binary representation of the data used over serial communication. Point-to-point serial connection. Messages are sent over Modbus networks RS-485, RS-422, and RS-232 physical signal standards, which describe the electric properties of serial communication drivers and receivers.

* Modbus TCP/IP: Transmission control protocol is an industrial Ethernet protocol that is suitable for multiple networks where a single device can communicate with multiple server units through the physical ethernet layer. It uses TCP IP at the transport layer which is useful for building a multi-point network. A message is wrapped firstly in a TCP packet than is wrapped in the IP packet that is afterward transmitted using ethernet electrical signaling. TSP is responsible for the correct achievement of data packets while IP assumes that messages are addressed and allocated correctly. An ethernet connection is dependable and way faster than a serial connection.

## Common Function Codes
Modbus function codes facilitate communication between a server device and client devices on a network. The server initiates requests to retrieve data or send commands to update the client's devices. As we discussed earlier function codes are typically two bytes long and perform operations like reading or writing to four memory registers: discrete inputs, coil outputs, input registers, and holding registers. These registers allow devices like VFDs to manage operations such as start/stop, set parameters such as speed, and display outputs such as frequency. Each function code has a particular purpose in controlling or monitoring devices connected through Modbus.

Read:
* 01 - Coil Status: This function reads the status of up to 2000 output coils.
* 02 -  Discrete Input Status: Reads the status of multiple input terminals, useful for HMI or SCADA screens. 
* 03 - Holding Registers: Retrieves the value of a previously set numeric setting. 
* 04 - Input Registers: Reads numeric values from devices, such as analog inputs.

Write:
* 05 - Single Coil: Sets a specific output coil to 1 (on) or 0 (off).
* 06 - Single Holding Register: Assigns a numeric value to a specific register.
* 15 - Multiple Coils: Sets a group of output coils on or off, useful for grouped outputs like those triggered by a door opening.
* 16 - Multiple Holding Registers: Sets multiple numeric registers at once.

# Read More:

Wikipedia: [Modbus](https://en.wikipedia.org/wiki/Modbus)

Wikipedia: [C Data Types](https://en.wikipedia.org/wiki/C_data_types)

Wikipedia: [Endianness](https://en.wikipedia.org/wiki/Endianness)
















