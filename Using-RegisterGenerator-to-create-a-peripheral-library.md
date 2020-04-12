Writing libraries for peripherals has traditionally ranged from mildly annoying to downright frustrating. Many modern peripheral ICs have dozens of configuration registers that must be set up precisely, and while some of these configuration values are fixed for most applications, these values can vary quite a bit depending on the user's goals. Most command/configuration register values are only a couple bits wide, so they are packed together in single registers, which means library code must carefully pack and unpack these bits when writing and reading these configuration registers.

Existing libraries are hand-written in an ad-hoc fashion to initialize these peripherals in a reasonable state, and provide some basic control over settings. If the user needs to use the sensor in a different fashion, they may be required to edit the library or manually issue commands to the sensor to change the operating modes.

Treehopper libraries are designed to initialize to reasonable defaults while also providing as much control as possible to the end user. This means libraries could have dozens of properties, many of which are enumerations, exposed to the end user which all must be juggled by the library.

To add insult to injury, these libraries should always be ported to each language Treehopper supports: C#, Python, Java, and C++.

RegisterGenerator is a small C# utility located in the treehopper-sdk repo used to automatically generate register access code for peripheral devices. The utility will parse JSON-formatted configuration structures located in the Libraries folder and process them through templates found in the Templates folder (one for C#, one for C++, one for Python, and one for Java). 

This utility is not a magic bullet: register configuration files must be written by hand from information in the datasheet, and only _register access code_ is generated. It is up to the library author to create the user-facing interface to the library, which should conform to the language features and conventions.

This page summarizes how to use the RegisterGenerator utility to create these libraries.

# Building the tool
RegisterGenerator is located in the root of the treehopper-sdk source tree. Inside, you'll find a sln/csproj you can open with standard .NET tooling to build the application. The application targets the Console Application .NET Framework 4.6 tooling, so you can use Visual Studio on Windows or Mono on Linux or macOS to build and run this tool.

# Overall workflow
RegisterGenerator processes register configuration files, in JSON format, and outputs C#, Java, C++, and Python files in their appropriate places in the source tree. The input and output directories are hard-coded inside the tool. The tool scans the treehopper-sdk\RegisterGenerator\Libraries folder for input JSON files to process, and creates outputs in the following directories:
* treehopper-sdk\C++\API\inc\Libraries
* treehopper-sdk\Java\api\treehopper.libraries\src\main\java\io\treehopper\libraries
* treehopper-sdk\NET\API\Treehopper.Libraries
* treehopper-sdk\Python\treehopper\libraries

The input and output directory structure must match; for example, **treehopper-sdk\RegisterGenerator\Libraries\IO\Adc\Ads1115.json** will get rendered to
* treehopper-sdk\C++\API\inc\Libraries\Libraries\IO\Adc\Ads1115Registers.h
* treehopper-sdk\Java\api\treehopper.libraries\src\main\java\io\treehopper\libraries\io\adc\ads1115\Ads1115Registers.java
* treehopper-sdk\NET\API\Treehopper.Libraries\IO\Adc\Ads1115.generated.cs
* treehopper-sdk\Python\treehopper\libraries\io\adc\ads1115_registers.py

Note that the tool automatically formats the file name and directory structure using the conventions of each language.

Once built, you can invoke the tool on the command line, with the location of the treehopper-sdk repo you'd like to process as the only argument: 
`PS> RegisterGenerator.exe C:\git\treehopper-sdk`
(This command line argument can also be set up in the project properties so you can invoke the tool from Visual Studio)

# Writing a new RegisterGenerator-processed library
If you'd like to write a new library for an I2C device using RegisterGenerator, there are three steps:
1. Creating the JSON configuration file containing the register set for the device
2. Generating the register access code using RegisterGenerator
3. Writing libraries that call into this code and provide a user-facing interface to the device.

## Creating the JSON file
The syntax is designed for brevity; many properties can be omitted to automatically substitute with reasonable defaults. The easiest way to learn the syntax is to study existing configuration files and adapt them to your needs. In case this documentation falls behind the code base, the best way to see how different properties are used is by studying **Register.cs** and **Value.cs** inside the root directory of RegisterGenerator (_not_ **Registers.cs** in the Templates folder).
 
### Top-most object
Each JSON config file starts with a top-level object with global configuration parameters

### Registers
A register is a logical grouping of one or more register values contained in one (or sometimes more than one) byte. 

Each register is created in the top-level object by creating a dictionary with the key equal to the register's name:
```javascript
{
   "multiRegisterAccess": "true",
   "registers" : {
     "enable": {...}, // create a register named "enable"
     "config": {...}, // create a register named "config"
     "dataX": {...},  // create a register named "dataX"
     ...
   }
}
```
**A note about naming:** Some vendors have notoriously cryptic names for registers, values, and enumerations in their documentation. Paradoxically, we want RegisterGenerator to produce register APIs that are both consistent with the datasheet, but also easy to read. To this, register names should be consistent with the datasheet unless the name is awkwardly cryptic. If a datasheet has reasonable register abbreviated names like "Config," "Pwr," "En," and "DatX," you should use these names. Some datasheets use full names in the textual documentation, but abbreviated names in register tables. We always prefer full names. If the datasheet only contains cryptic names like "InUThs" and "Cmq" those register names should be replaced with "InterruptUpperThreshold" or "ComparatorQueue" respectively. These expanded names may not be directly found in the datasheet; it's good practice to add a comment in the JSON file in case there is any question about the name. Avoid renaming registers completely to suit your preferences; for example, do not rename "TRIS_A" to "IODirectionPortA."

The value of the key is an object with required properties:
* address (string): the hex representation (e.g., "0x24") of the address of the register.
* **width** (integer) the number of bits in the register if the register should be accessed whole, _or_ a **values** object if bits (or groups of bits) in the register should be accessed individually. 

There are optional parameters:
* **access**: (string) either _"write"_ or _"read"_ if the register is write-only or read-only _(if not specified, assume read-write)_
* **isSigned**: (string) either _"true"_ or _"false"_ if the register should be interpretted as a signed or unsigned value (if not specified, assume unsigned). Specifying this property only makes sense if the register is accessed directly, without a **values** field.
* **isBigEndian**: (string) either _"true"_ or _"false"_ if the register stores data in a big-endian format. Specifying this property only makes sense if the register is accessed directly and has a width greater than 8 bits. If not specified, assume false.
* **offset**: (string) the number of bits offset from the right to access this register. For example, if a 12-bit register is left-aligned inside a 16-bit container, specify "4". If not specified, assume 0.

### Register values
While some registers (such as a 12-bit output data register from a sensor) are accessed whole, many configuration registers are broken into individual bits (or multi-bit enumerations). If this is the case, the register should specify a "values" object consisting of the required parameter:
* name: (string) the name of the value. This should follow the same guidelines as above.

There are several optional parameters:
* **offset**: (int) the number of bits, from the right, that this register value should be offset. If not specified, this is calculated automatically.
* **width**: (int) the width of the register value, in bits. If not specified, assume 1.
* **isSigned**: (string) either _"true"_ or _"false"_ if the register's value is signed
* **enum**: specifies the enumeration that this register should map to. If not specified, assume the register is numeric.

Many configuration registers are only 1 bit wide, which is the default width if not specified. The offset value only needs to be specified if you need to skip over an unused/reserved bit; otherwise, it will automatically increment. Make sure to create the register values in order from LSB to MSB.

Consequently, many registers are quite concise to define. Consider the [INT1_CFG register from the LIS3DH accelerometer](https://www.st.com/resource/en/datasheet/lis3dh.pdf#page=41):
| 7   | 6  | 5    | 4    | 3    | 2    | 1    | 0    |
|-----|----|------|------|------|------|------|------|
| AOI | 6D | ZHIE | ZLIE | YHIE | YLIE | XHIE | XLIE |

All the bits in the register can be specified quite briefly so long as they are written starting with the least-significant bit:
```javascript
"int1Cfg" : {
    "address": "0x30",
    "values" : {
        "enableXLowEvent" : {},
        "enableXHighEvent" : {},
        "enableYLowEvent" : {},
        "enableYHighEvent" : {},
        "enableZLowEvent" : {},
        "enableZHighEvent" : {},
        "enable6D" : {},
        "andOrInterruptEvents" : {}
    }
}
```
_(Here, we are using expanded names to make the generated registers more readable)_

### Enumerations
One of the most powerful features of RegisterGenerator is that it can automatically generate enumerations, which are commonly found in datasheets. 

As an example, consider the [Control register from the AMS TSL2591](https://ams.com/documents/20143/36005/TSL2591_DS000338_6-00.pdf#page=12):
<table>
<thead>
<tr>
<th>Fields</th>
<th>Bits</th>
<th colspan="2">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRESET</td>
<td>7</td>
<td colspan="2">System reset. When asserted, the device will reset equivalent to a power-on reset. SRESET is self-clearing.</td>
</tr>
<tr>
<td>Reserved</td>
<td>6</td>
<td colspan="2">Reserved. Write as 0.</td>
</tr>
<tr>
<td rowspan="6">AGAIN</td>
<td rowspan="6">5:4</td>
<td colspan="2">ALS gain sets the gain of the internal integration amplifiers for both photodiode channels.</td>
</tr>
<tr>
<td><strong>FIELD VALUE</strong></td>
<td><strong>DESCRIPTION</strong></td>
</tr>
<tr>
<td>00</td>
<td>Low gain mode</td>
</tr>
<tr>
<td>01</td>
<td>Medium gain mode</td>
</tr>
<tr>
<td>10</td>
<td>High gain mode</td>
</tr>
<tr>
<td>11</td>
<td>Maximum gain mode</td>
</tr>
<tr>
<td>Reserved</td>
<td>3</td>
<td colspan="2">Reserved. Write as 0.</td>
</tr>
<tr>
<td rowspan="8">ATIME</td>
<td rowspan="8">2:0</td>
<td colspan="2">ALS time sets the internal ADC integration time for both photodiode channels.</td>
</tr>
<tr>
<td><strong>FIELD VALUE</strong></td>
<td><strong>INTEGRATION TIME</strong></td>
</tr>
<tr>
<td>000</td>
<td>100 ms</td>
</tr>
<tr>
<td>001</td>
<td>200 ms</td>
</tr>
<tr>
<td>010</td>
<td>300 ms</td>
</tr>
<tr>
<td>011</td>
<td>400 ms</td>
</tr>
<tr>
<td>100</td>
<td>500 ms</td>
</tr>
<tr>
<td>101</td>
<td>600 ms</td>
</tr>
</tbody>
</table>
Here, both AGAIN and ATIME must be specified according to the list of values given in the datasheet.

Typical libraries either require the user to know the integer representation of these values (forcing them to write hard-to-read code like `sensor.atime = 3`), or the library tries to convert a user-supplied value (leading to undefined behavior if the user were to write something like `sensor.atime = 350`).

RegisterGenerator will create (optionally publicly-visible) strongly-typed enumerations, allowing the user to write consistent code like `Sensor.AlsTime = AlsTime.Time_400ms`, while matching the naming conventions of their programming language.

Enum values are dictionary entries where the key is the enum value name, and the value is the corresponding integer that ought to be assigned to the register. If this value is null, RegisterGenerator will automatically calculate this value sequentially, starting from 0.

Here's the corresponding RegisterGenerator code for the above table:
```javascript
"config" : {
    "address" : "0xA1",
    "access" : "write",
    "values" : {
        "alsTime" : {
          "width": "3",
          "enum": {
            "isPublic": "true",
            "values": {
              "Time_100ms": null,
              "Time_200ms": null,
              "Time_300ms": null,
              "Time_400ms": null,
              "Time_500ms": null,
              "Time_600ms": null
            }
          }
        },

        "alsGain" : {
            "width" : 2,
          "enum": {
            "isPublic" : "true",
            "values": {
              "Low": null,
              "Medium": null,
              "High": null,
              "Max": null
            }
          }
        }, 

        "systemReset" : {
            "offset" : 7
        }
    }
}
```
## Generating the register access code
Once you've written the JSON config file, you can run the RegisterGenerator tool following the directions above. You will find new generated source files in the source tree, ready to be consumed by your library.

## Creating the library
With the register access code generated, you can now create a public class for your device. Generally, this class will take an instance of an I2C or SPI interface, with other device-specific parameters.
The generated register set can be constructed with a reference to an IRegisterManagerAdapter that handles the actual communication. The SMBusRegisterManagerAdapter class provides a suitable implementation for most I2C devices, but if your device uses a non-standard mechanism for accessing registers (or uses an alternative interface, such as SPI), you'll need to provide an implementation of this interface.

As an example, here is the C# constructor for the Adxl345 accelerometer:
```csharp
public Adxl345(I2C i2c, bool altAddressPin = false, int rate = 100)
{
    _dev = new SMBusDevice((byte)(!altAddressPin ? 0x1D : 0x53), i2c, rate);
    registers = new Adxl345Registers(new SMBusRegisterManagerAdapter(_dev));
    registers.powerCtl.sleep = 0;
    registers.powerCtl.measure = 1;
    registers.dataFormat.range = 0x00;
    registers.dataFormat.fullRes = 1;
    Task.Run(() => registers.writeRange(registers.powerCtl, registers.dataFormat)).Wait();
}
```