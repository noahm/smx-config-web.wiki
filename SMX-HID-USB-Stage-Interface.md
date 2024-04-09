# StepManiaX HID/USB Stage Interface

This section of the wiki is going to attempt to document and explain how the SMX Stage hardware interacts through the USB/HID interface.

## How to Send/Receive from the HID Interface

Firstly, in my experience, the SMX Interface does not support `featureReport`s in any HID implementations I have tested, which includes [Web HIDDevice](https://developer.mozilla.org/en-US/docs/Web/API/HIDDevice) and [hidapi](https://github.com/libusb/hidapi/blob/c2ffb03ef6f4cfc5de005adb6d37aa45cbd7d68b/windows/hid.c#L98). 

### HIDDevice
For `HIDDevice`, I had to use the `sendReport()` function to send data, and the `inputReport` event to receive data.

When using `HIDDevice.sendReport()`, it takes in 2 arguments: `reportId`, and `data`.
When talking to the SMX Interface you must always use a `reportId` of `5` as this is the report ID that it listens on. 
For the data, you can only send a maximum of 63 8-bit bytes of data plus the `reportID` which will come out to a 64 byte packet. 

When reading data from the `inputReport` events, you will see data coming in on two different `reportID`s.

reportID = 3: This is the stage input data that constantly gets sent from the stage.  
reportID = 6: This contains responses to any queries sent to the stage. 

As with the sent data, read in data will be 64 byte packets. 1 byte for the report ID, and 63 bytes for the data.

### hidapi
For `hidapi`, I had to simply use the `write` and `read` functions to send data and receive data respectively.

Since the `write` function for `hidapi` only takes in a single argument (data), we prepend the `reportID` of 5 to every 64 byte packet we send down the line.

Similarly to `HIDDevice`, the `read` function will return 64 byte packets with the `reportID` as the first byte. 

## SMX Interface Packet Format

As mentioned above, the interface deals strictly in 64 8-bit byte packets, with the first byte being the report ID for both input and output. The data must always be 64 bytes, so it must be padded with `0`'s if the data being sent is smaller than 64 bytes. 

### Endienness
Please Note: The SMX Stage sends and receives data in `LittleEndian` mode for all of its communication.

### Special Packet Flags
We will see below that the packets use these flags to signify what type of packet we are sending or receiving. 

- 0x4: Start of Command
- 0x1: End of Command
- 0x2: Host Command Finished
- 0x7: Acknowledgement

### Send (ReportID 5) and Receive (ReportID 6) Packet format

Let's look at a device info packet request. which only consists of a single packet.

The packet is split into the following sections:
```
[ 5, 5, 1, 105, 0, ..., 0]
|__|__|__|____|__________|
|  |  |  |    |
|  |  |  |    |___________ 5. Data/Padding bytes
|  |  |  |________________ 4. Device Info Command. 105 = ASCII value for "i"
|  |  |___________________ 3. The size of the total data in this particular packet
|  |______________________ 2. The packet flag byte for this packet. 0x4 (Start of Command) | 0x1 (End of Command)
|_________________________ 1. The report ID for the packet
```
1. Report ID: On sends, this will *always* be 5. On receives, this will either be 3 or 6.
2. Packet Flag: This flag defines what kind of packet this is. 
3. Data Size: The amount of data in 8-bit bytes that the interface should read from this packet.
4. Command: The actual command we are sending.
5. Data/Padding: Either the data we are sending, or padding with 0's.

Now let's look at a multi packet request so we can dive into what the `Packet Flag`s mean. 

Let's look at a WriteConfigV5 command:
```
Packet 1
[ 5, 4, 61, 87, ...]
|__|__|___|___|____|
|  |  |   |   |    
|  |  |   |   |_____ 5. Data Bytes
|  |  |   |_________ 4. Write Config Command. 87 = ASCII value for "W"
|  |  |_____________ 3. The size of the total data in this particular packet (1 byte for command + 60 bytes for data)
|  |________________ 2. The packet flag byte for this packet. 0x4 (Start of Command)
|___________________ 1. The report ID for the packet

Packet 2 to N
[ 5, 0, 61, ...]
|__|__|___|____|
|  |  |   |
|  |  |   |_____ 4. Data Bytes
|  |  |_________ 3. The size of the total data in this particular packet (61 bytes of data)
|  |____________ 2. The packet flag byte for this packet. 0x0 (Absence of packet flag. Just Data)
|_______________ 1. The report ID for the packet

Last Packet
[ 5, 1, 2, ...]
|__|__|___|____|
|  |  |   |
|  |  |   |_____ 4. Data/Padding Bytes
|  |  |_________ 3. The size of the total data in this particular packet (2 bytes of data, the rest would be padding)
|  |____________ 2. The packet flag byte for this packet. 0x1 (End of Command)
|_______________ 1. The report ID for the packet
```

The data we read back from the SMX Interface is formatted in the same way when we are looking at data coming in on `Report ID` 6.

There are 2 special flags that can be found on Report ID 6: Command Finished, and Acknowledgement

The Command finished flag (0x2) can be added to the flag of any incoming packet (as far as I can tell). This lets us know that a command we wrote to the device has finished executing, and it's safe to start writing another.

```
[6, 6, 61, ...]
|__|__|___|____|
|  |  |   |
|  |  |   |_____ 4. Data/Padding Bytes
|  |  |_________ 3. The size of the total data in this particular packet
|  |____________ 2. The packet flag byte for this packet. 0x4 (Start of Command) | 0x2 (Host Command Finished)
|_______________ 1. The report ID for the packet
```

The Acknowledgement packet is simply the number 7, with no data. This command tells us that the interface has acknowledged a command we have sent. This is typically the response we see when we send a command that we don't expect to receive data back for.

```
Acknowledgement Packet
[6, 7, ...]
|__|__|___|
|  |  |
|  |  |____ 3. All 0's
|  |_______ 2. The packet flag byte for this packet. 0x7 (Acknowledgement)
|__________ 1. The report ID for the packet
```

### Receive (ReportID 3) Packet format

Report ID 3 will consistently get data sent to it from the SMX Interface. This data consists of a 16-bit LittleEndian encoded bit mask.

This is what we would receive if `up` and `down` were currently activated.
```
[ 3, 130, 0]
|__|____|___|
|  |    |
|  |    |____ 3. The first byte
|  |_________ 2. The second byte
|____________ 1. The report ID for the packet
```

To read this data, we first take the 2 given bytes and combine them into LittleEndian mode.

```
130 = 10000010
  0 = 00000000
Combined = 0 130 = 00000000 10000010
```

From there, we simply use a bitmask to determine which panel is currently activated. 
The bitmasks for the 9 panels are as follows:

- 0x001: Up Left
- 0x002: Up
- 0x004: Up Right
- 0x008: Left
- 0x010: Center
- 0x020: Right
- 0x040: Down Left
- 0x080: Down
- 0x100: Down Right

Or in another way:

```
0 0 0 0 0 0 0 0 1 0 0 0 0 0 1 0
              | | | | | | | | |_ Up Left
              | | | | | | | |___ Up
              | | | | | | |_____ Up Right
              | | | | | |_______ Left
              | | | | |_________ Center
              | | | |___________ Right
              | | |_____________ Down Left
              | |_______________ Down
              |_________________ Down Right
```
