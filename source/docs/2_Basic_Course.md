# 2. Basic Course

<p id ="anther2.1"></p>

## 2.1 Program Download (Must Read)

### 2.1.1 Preparation

* **Module Connection**

1)  Connect the WonderMK vision module to the PC using a Type-C data cable as shown in the figure below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2) Double-click to open CanMV IDE K230.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection icon in the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After a successful connection, the icon shown below appears at the bottom left of the CanMV IDE software.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

5) If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button and the following pop-up window will appear. Click **OK** and then recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />



> [!NOTE]
>
> **Connection failure causes and solutions:**
>
> * **Connection cable is not a data cable: Some Type-C cables only support charging and cannot transmit data. Use a Type-C cable with data transfer function for connection. The Type-C cable provided by Hiwonder is a data cable.**
>
> * **Other K230 firmware has been flashed: Reflash the factory firmware and then proceed with the connection.**

### 2.1.2 Program Execution and Download

The WonderMK vision module program has two operation modes: **Online Operation** and **Offline Operation**. The following uses **FPIOA.py** as an example.

**Online Operation**:  

Connect the device, and then drag the program to the CanMV IDE K230 code editing area. Next, click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" /> at the bottom left corner to run the program online, as shown below.

> [!NOTE]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved in the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline Operation**

1. After connecting, drag the program to the CanMV IDE K230 code editing area. Next, click **Tools** on the toolbar. Then, select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Next click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. A prompt appears after a successful write. Click **OK**. This saves the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.



## 2.2 FPIOA 

### 2.2.1 Experiment Overview

This section uses a program to learn about FPIOA to configure physical pins. The FPIOA pin multiplexer module is primarily responsible for configuring the function of physical pins. In an SoC, although many functions are available, the limited number of pins means multiple functions may share the same I/O pin. In this case, each pin can enable only one function at a time, so the appropriate function must be selected and activated through IOMUX, which is the FPIOA.

### 2.2.2 Program Execution and Download

Locate the **FPIOA.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.2.3 Program Outcome

After the program runs, the serial terminal outputs the current configuration of Pin0, the available pins for the IIC0_SDA function, and the function numbers of Pin0 and Pin2 before and after configuration. The program sets Pin0 to GPIO0 and Pin2 to GPIO2. After configuration, query again to see that both Pin0 and Pin2 are in the corresponding GPIO functions, indicating that the FPIOA pin multiplexing configuration takes effect.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image001.png"  />

### 2.2.4 Program Analysis

* **View Pin Functions**

```
# View current configuration of pin 0
fpioa.help(0)

# Print all configurations supporting I2C Data Pin (IIC0_SDA)
fpioa.help(FPIOA.IIC0_SDA, func=True)

# Read current functions of pin 0 and pin 2 before configuration
pin0_func_before = fpioa.get_pin_func(0)
pin2_func_before = fpioa.get_pin_func(2)
```
1)   `fpioa.help(0)`: View the pin0 configuration.

2) `fpioa.help(FPIOA.IIC0_SDA, func=True)`: Query the configuration supporting the I2C data pin  (IIC0_SDA).

3) `fpioa.get_pin_func()`: Read the current function of the pin.

* **Set Pin Functions**

```
# Set pin 0 to the standard GPIO0 function
fpioa.set_function(0, FPIOA.GPIO0)

# Set pin 2 as GPIO2 and configure input/output parameters
fpioa.set_function(
    2,
    FPIOA.GPIO2,
    ie=1,   # Input enable
    oe=1,   # Output enable
    pu=0,   # Pull-Up disabled
    pd=0,   # Pull-Down disabled
    st=1,   # Schmitt trigger: A hysteresis input judgment circuit to stabilize high and low level readings
    ds=7    # Drive strength
)
```

1)  `fpioa.set_function(0, FPIOA.GPIO0)`: Set pin0 to GPIO0.

2)  `fpioa.set_function(2, FPIOA.GPIO2, ie=1, oe=1, pu=0, pd=0, st=1, ds=7)`: Set pin2 to GPIO2 function. Enable input and output. Disable pull-up and pull-down. Enable Schmitt trigger. Set drive strength to 7.

* **Query Function Correspondence**

```
# Check which physical pins GPIO0 and GPIO2 are currently mapped to.
gpio0_pin = fpioa.get_pin_num(FPIOA.GPIO0)
gpio2_pin = fpioa.get_pin_num(FPIOA.GPIO2)
```

1) `fpioa.get_pin_num()`: Query the physical pin to which a specified function is currently mapped.
2) `fpioa.get_pin_func()`: Query the function currently configured for a specified physical pin.



## 2.3 GPIO

### 2.3.1 Experiment Overview

This section describes how to use the program to learn the GPIO functions of the WonderMK vision module. It also covers configuring each pin as input or output mode, supporting pull-up and pull-down resistor configuration and drive strength settings.

### 2.3.2 Program Execution and Download

Find the **GPIO.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.3.3 Program Outcome

After the program runs, the code initializes GPIO2 as output mode and sets it to high level and then low level in sequence. The `pin.value()` function reads the level status of GPIO2. The terminal prints the level status of GPIO2 as `1` and `0` as shown below.

<div align="center">
  <img class="common_img" src="../_static/media/chapter_2/section_3/media/image19.png" width="48%" />
  <img class="common_img" src="../_static/media/chapter_2/section_3/media/image03.png" width="48%" />
</div>



### 2.3.4 Program Analysis

```
from machine import Pin

# Configure pin 2 as output mode with no pull-up or pull-down and drive strength of 7
pin = Pin(2, Pin.OUT, pull=Pin.PULL_NONE, drive=7)

# Set pin 2 to output high level
pin.value(1)

# Set Pin 2 to output low level
pin.value(0)

# Read the current pin state.pin.value() without an argument reads the current pin state.
pin.value()
```

`pin = Pin(2, Pin.OUT, pull=Pin.PULL_NONE, drive=7)`

1)  `index`: Physical pin number, with a range of [0, 63].

2)  `mode`: Pin mode supports input mode or output mode.

3)  `pull`: Pull-up and pull-down configuration is optional. The default setting is `Pin.PULL_NONE`.

4)  `drive`: Drive capability configuration optional. The default value is 7.

5)  `value`: Set the default output value of the pin.

<table style="border-collapse: collapse; width: 100%; border: 1px solid #ddd;">
  <thead>
<tr>
  <th style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold;">Mode type</th>
  <th style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold;">Parameter name</th>
  <th style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold;">Function description</th>
</tr>
  </thead>
  <tbody>
<tr>
  <td rowspan="2" style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold; vertical-align: middle;">Pin mode</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Pin.IN</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Set to input mode</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Pin.OUT</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Set to output mode</td>
</tr>
<tr>
  <td rowspan="3" style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold; vertical-align: middle;">Pull-up/pull-down</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">PULL_NONE</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Disable pull-up and pull-down resistors</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">PULL_UP</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Enable pull-up resistor</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">PULL_DOWN</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Enable pull-down resistor</td>
</tr>
<tr>
  <td rowspan="5" style="border: 1px solid #ddd; padding: 10px; text-align: center; font-weight: bold; vertical-align: middle;">Interrupt trigger</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">IRQ_FALLING</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Trigger interrupt on falling edge</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">IRQ_RISING</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Trigger interrupt on rising edge</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">IRQ_LOW_LEVEL</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Trigger interrupt on low level</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">IRQ_HIGH_LEVEL</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Trigger interrupt on high level</td>
</tr>
<tr>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">IRQ_BOTH</td>
  <td style="border: 1px solid #ddd; padding: 10px; text-align: center;">Trigger interrupt on both edges (rising and falling)</td>
</tr>
  </tbody>
</table>

## 2.4 UART

### 2.4.1 Experiment Overview

This section uses a program to learn the UART related functions of the WonderMK vision module. Note that the chip on the WonderMK vision module has a total of 5 UART groups. UART0 and UART3 are occupied by the system. Only UART1, UART2, and UART4 are available. Connect their TX and RX pins to the header pins through IOMUX for normal use.

### 2.4.2 Program Execution and Download

Find the **UART.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [2.1 Program Download](#anther2.1).

### 2.4.3 Program Outcome

> [!NOTE]
>
> * **Prepare a USB to TTL module and connect it to the WonderMK vision module as shown below.**
>
> <img class="common_img" src="../_static/media/chapter_2/section_3/media/image24.png" style="width:400px;"  />

After opening the serial port debugging assistant, continuous output of `UART3 test` can be observed. If `hello` is sent through the debugging assistant, the `hello` sent by the serial port assistant can be viewed in the IDE serial terminal.

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image06.png"  />

### 2.4.4 Program Analysis

* **Import Corresponding Library Files**

```
from machine import UART, FPIOA
import time
```

1. The `from machine import UART, FPIOA` statement imports the UART and FPIOA library files.
2. The `import time` statement imports the time library file.

* **Define Serial Port Parameter Configuration**

```
BAUDRATE = 115200          # Set serial communication baud rate to 115200 bps
UART_TX_PIN = 50           # UART3 TX (transmit) pin number
UART_RX_PIN = 51           # UART3 RX (receive) pin number
```
* **FPIOA Pin Mapping**

```
# Create an FPIOA object to configure FPIOA functions
fpioa = FPIOA()

# Map physical pin 50 to UART3 transmit pin txd with oe=1 for output enable.
fpioa.set_function(UART_TX_PIN, FPIOA.UART3_TXD, oe=1)

# Map physical pin 51 to the receive pin RXD of UART3. Set ie=1 to enable input.
fpioa.set_function(UART_RX_PIN, FPIOA.UART3_RXD, ie=1)
```

- **UART Initialization**

```python
u1 = UART(
    UART.UART3,            # Use UART3 hardware serial port
    baudrate=BAUDRATE,     # Set baud rate
    bits=UART.EIGHTBITS,   # Data bits: 8 bits
    parity=UART.PARITY_NONE,  # Parity: none
    stop=UART.STOPBITS_ONE    # Stop bits: 1 bit
)
```

The `u1 = UART()` creates a UART3 object and configures communication parameters.

* **Data Buffer**

```
buf = b""
```

The `buf = b""` is used to cache received serial port data of byte type.

* **Main Program**

```
try:
    # Infinite loop, continuously perform serial communication
    while True:

        # ---------- read() ----------
        # read(): Read all available bytes from the serial buffer at once
        r = u1.read()

        # If data is successfully read (not None)
        if r:
            buf += r                      # Append new data to the buffer
            print("received:", r.decode())  # Decode to string and print


        # ---------- readline() ----------
        # readline(): Read a line of data, terminated by \n
        r_line = u1.readline()

        # If a complete line is successfully read
        if r_line:
            # Decode, strip whitespace, and print
            print("readline() received:", r_line.decode().strip())


        # ---------- readinto() ----------
        # Create a bytearray of length 8 bytes to store received data
        b_array = bytearray(8)

        # readinto(): Write data directly into an existing bytearray
        r_len = u1.readinto(b_array)

        # If data is actually read
        if r_len:
            # Only print the portion with valid data length
            print("readinto() received:", b_array[:r_len])


        # ---------- Buffer parsing ----------
        # If the buffer contains a newline character, it means a complete command was received
        if b'\n' in buf:
            # Split by the first newline character
            line, buf = buf.split(b'\n', 1)

            # Decode byte data to string, ignoring invalid characters
            cmd = line.decode(errors="ignore").strip()

            # Print the parsed complete command
            print("Buffered command:", cmd)


        # ---------- Periodic send test data ----------
        # Send a test string via UART3 (including carriage return and line feed)
        u1.write(b"UART3 test\r\n")

        # Delay 0.5 seconds to avoid sending too fast
        time.sleep(0.5)
```
* **Resources Release**

```
finally:
    # Deinitialize UART to release hardware resources
    u1.deinit()

	# Cleanup Complete Prompt
    print("Cleanup complete.")
```

## 2.5 I2C

### 2.5.1 Experiment Overview

This experiment uses **WonderMK as the IIC slave** and an external **ESP32 as the IIC master** for communication testing. On the WonderMK side, initialize it as a slave device using `I2C_Slave`. Set the slave address to `0x10` and the mapped memory size to 20 bytes. Multiplex GPIO11 and GPIO12 as the IIC SCL and SDA pins respectively. The ESP32 master actively writes data to the WonderMK slave. The WonderMK slave polls in the program to detect changes in the mapped memory. After detecting new data written by the master, wait for a short period to ensure the current IIC write transaction is complete. Then read the full 20 bytes of data and print the received content. Next, the WonderMK writes the received data back to the slave mapped memory for the ESP32 master to read and verify again. Additionally, the WonderMK provides a data update notification signal by briefly pulling GPIO14 low for future expansion of the master-slave handshake mechanism. Overall, this experiment verifies the IIC master-slave communication flow where the ESP32 master writes data to the WonderMK slave and the WonderMK slave receives and returns data.

**WonderMK IIC Interface**

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image18.png" width="800px"   />

**Master-Slave Connection Diagram**

<img class="common_img" src="../_static/media/chapter_2/section_4/media/image007.png" width="800px"   />

> [!NOTE]
>
> - **Pin Descriptions:** 
>
> **ESP32 SDA (GPIO17) <--> WonderMK SDA (GPIO12)**
> **ESP32 SCL (GPIO16) <--> WonderMK SCL (GPIO11)**
> **ESP32 GND <--> WonderMK GND**
>
> - **An external host device is required to be connected for this experiment as shown in the figure. The host program can be referenced in the IIC_master.cpp file located in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder under the same directory as this document.**
>
> - **The WonderMK vision module chip integrates five I2C hardware modules internally, supporting standard mode at 100 kb/s, fast mode at 400 kb/s, and high-speed mode at 3.4 Mb/s. The output IO for the I2C channel can be configured through the IOMUX module.**

### 2.5.2 Program Execution and Download

Find the **IIC.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [2.1 Program Download](#anther2.1).

### 2.5.3 Program Outcome

After the program runs, the device is successfully initialized as an IIC slave with address `0x10` and a mapped memory size of 20 bytes and an available slave device is detected. When the master continuously writes data to the slave, the slave detects changes in the mapped memory, reads the complete 20-byte data, and prints it out. From the printed results, the initial part of each received data packet is largely consistent, with the last byte incrementing from `00` to `06`, indicating that the master is continuously sending different data packets. After receiving the data, the slave writes the data back to the mapped memory for the master to read, and briefly pulls GPIO14 low to notify the master that the data has been updated.

<img class="common_img" src="../_static/media/chapter_2/section_4/media/image12.png"  />

### 2.5.4 Program Analysis

* **Import Corresponding Library Files**

```
from machine import Pin, FPIOA, I2C_Slave   # Import GPIO, FPIOA, and I2C slave classes
import time                                # Import time module for delays
import os                                  # Import OS module for scheduling/debugging
```

* **Initialize Pins**

```
# ================= FPIOA Initialization =================

fpioa = FPIOA()                  # Instantiate FPIOA for pin function mapping

# ================= GPIO Notification Pin Configuration =================

I2C_SLAVE_ADDR = 0x10  # Set I2C slave address to 0x10
I2C_MEM_SIZE = 20  # Set I2C slave mapped memory size to 20 bytes

I2C_SCL_PIN = 11  # Set I2C SCL clock line to use GPIO11
I2C_SDA_PIN = 12  # Set I2C SDA data line to use GPIO12

NOTIFY_PIN = 14  # Set the GPIO pin for the notification host to GPIO14
```
* **I2C2 Pin Multiplexing**

```
fpioa.set_function(I2C_SCL_PIN, FPIOA.IIC2_SCL, pu=1)  # Map GPIO11 to the SCL clock line of I2C2 with pull-up enabled
fpioa.set_function(I2C_SDA_PIN, FPIOA.IIC2_SDA, pu=1)  # Map GPIO12 to the SDA data line of I2C2 with pull-up enabled
```

* **Create I2C Slave Object**

```
i2c_slave = I2C_Slave(  # Create an I2C slave object
    device_id[0],  # Use the first found I2C slave device ID
    addr=I2C_SLAVE_ADDR,  # Set the I2C slave address to I2C_SLAVE_ADDR
    mem_size=I2C_MEM_SIZE  # Set the I2C slave mapped memory size to I2C_MEM_SIZE
)  # I2C slave object created
```
* **Waiting for Master Data and Reading Mapped Memory Values**

```
last_data = i2c_slave.readfrom_mem(0, I2C_MEM_SIZE)  # Read current mapped memory content once at startup as the previous data

while True:  # Enter infinite loop to continuously detect whether the master has written new data
    current_data = i2c_slave.readfrom_mem(0, I2C_MEM_SIZE)  # Read current 20-byte data starting from mapped memory address 0

    if current_data != last_data:  # Check if current data differs from previous data; if different, new data may have been written
        # Do not use current_data directly, as it may be a partial packet captured mid-transmission  # Indicates current_data may not be complete
        stable_data = read_mem_stable()  # Wait for I2C write to stabilize, then read complete data again

        if stable_data != last_data:  # Check if the stable data still differs from previous data
            handle_received_data(stable_data)  # If data has indeed changed, process the received new data
            last_data = stable_data  # Save this stable data as previous data for next comparison

    time.sleep_ms(POLL_INTERVAL_MS)  # Delay for POLL_INTERVAL_MS milliseconds to control polling frequency
    os.exitpoint()  # Set a program exit checkpoint to facilitate IDE interruption
```

* **Print Received Data**

```
print("RX:", data.hex())  # Convert the received data to a hexadecimal string and print it
```

* **Write Data Back to I2C Memory**

```
    i2c_slave.writeto_mem(0, data)  # Write the received data starting from mapped memory address 0 for the host to read
```

* **Notify Host**

```
    notify_master()  # Call the function to inform the host via GPIO14 that data has been updated
```

## 2.6 SPI

### 2.6.1 Experiment Overview

This experiment demonstrates how to use SPI to communicate with an external Flash chip on the WonderMK vision module. The program configures designated pins as QSPI signals through IOMUX, sends reset and read ID commands to the GD25LQ128 Flash, and finally prints the read device ID.

This experiment introduces SPI pin multiplexing configuration, basic transmission and reception procedures, and the method to verify SPI communication by reading the chip ID.

> [!NOTE]
>
> **The WonderMK vision module integrates three SPI hardware modules internally, supporting chip select polarity configuration and adjustable clock rates.**

### 2.6.2 Program Execution and Download

Find the **SPI.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.6.3 Program Outcome

The SPI interface communicates with external devices. Specifically, the program configures GPIO pins to operate an external SPI flash memory such as GD25LQ128 and then communicates with it through the SPI protocol to read the device ID information.

<img class="common_img" src="../_static/media/chapter_2/section_5/media/image12.png"  />

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image21.png" width="800px"   />

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image23.png" width="800px"   />

<img class="common_img" src="../_static/media/chapter_2/section_3/media/image22.png" width="800px"   />

> [!NOTE]
>
> * **No electrical connection exists between SPI signals and GPIO32 through GPIO35. Only the interface and ground reference are shared.**
> * **That is, GPIO15 and GPIO32, GPIO14 and GPIO33, GPIO18 and GPIO34, GPIO17 and GPIO35 share the same interface.**

### 2.6.4 Program Analysis

```
# Create a FPIOA object
a = FPIOA()
```

This line of code instantiates FPIOA.

* **Configure QSPI Function**

```
# Configure GPIO14 to GPIO17 as QSPI Functions
a.help(14)
a.set_function(14, a.QSPI0_CS0)
a.help(14)

a.help(15)
a.set_function(15, a.QSPI0_CLK)
a.help(15)

a.help(18)
a.set_function(18, a.QSPI0_D2)
a.help(18)

a.help(17)
a.set_function(17, a.QSPI0_D1)
a.help(17)
```

1)  Configure GPIO14 through GPIO17 for the corresponding QSPI interface function.

2) Set GPIO14 to `QSPI0_CS0` which is the SPI chip select signal `（CS）`.

3) GPIO15 is set to `QSPI0_CLK` which is the SPI clock signal `（CLK）`.

4)  GPIO18 is set to `QSPI0_D0`, the SPI data line `D2（MOSI）`.

5) Set GPIO17 to `QSPI0_D1` which is the SPI data line `D1（MISO）`.

* **Set SPI Parameters**

```
# Instantiate SPI(1) with 5MHz, polarity 0, phase 0, 8-bit data width
spi = SPI(1, baudrate=5000000, polarity=0, phase=0, bits=8)
```

The program instantiates an SPI interface through the SPI module and sets the following parameters. The code sets the ID to 1, the baud rate to 5 MHz, the clock polarity to 0, the clock phase to 0, the data bit width to 8 bits.

* **Reset SPI Flash and Read Device ID**

```
# Enable GD25LQ128 Reset Sequence
spi.write(bytes([0x66]))
spi.write(bytes([0x99]))

# Read ID Command 0x9F Plus 3 Placeholder Bytes for a Total of 4 Bytes
write_buf = bytes([0x9F, 0x00, 0x00, 0x00])
read_buf = bytearray(4)

spi.write_readinto(write_buf, read_buf)
print("ID:", read_buf[1:])  # ID is typically in the last 3 bytes
```
1)  `write_buf`: Byte data to write. `0x9F` is the read ID command followed by three placeholder bytes `0x00`.

2)  `read_buf`: Used to store data returned from the SPI device (4 bytes).

3)  `spi.write_readinto(write_buf, read_buf)`: Send a command and read the response, then write the read data.

* **Alternative Command Format for Reading Device ID**

```
write_buf = bytes([0x90, 0x00, 0x00, 0x00])
read_buf = bytearray(4)
spi.write_readinto(write_buf, read_buf)
print("ID:", read_buf[2:4])
```

1) `0x90`: This is also a read ID command. Unlike the `0x9F` command, this command returns 2 bytes of ID data.

2)  `write_buf`: Write byte data. `0x90` is the command to read the ID, followed by three placeholder bytes `0x00`.

3)  `read_buf`: Store the returned 4-byte data.

4)  `spi.write_readinto(write_buf, read_buf)`: Send a command and read the response. Then store the read data into `read_buf`.



## 2.7 PWM

### 2.7.1 Experiment Overview

This experiment demonstrates how to use PWM to control a buzzer on the WonderMK vision module. The program first configures pin43 as PWM1 output through FPIOA or IOMUX, then creates a PWM channel 1 object and sets different output frequencies to drive the buzzer. After the experiment starts, the buzzer sounds at 200 Hz for 1 second, then switches sequentially to 400 Hz, 600 Hz, 800 Hz, and 1000 Hz, with each frequency lasting 1 second. Finally, the duty cycle is set to 0 to stop the buzzer.

This experiment helps understand the basic usage of PWM and how frequency changes affect the buzzer tone. A higher frequency generally produces a higher pitched tone. The duty cycle controls the ratio of high to low levels in the PWM output. In this experiment, set the duty cycle to 50% to keep the buzzer sounding steadily.

> [!NOTE]
>
> **The WonderMK Vision Module contains two PWM hardware modules, each with three output channels. The output frequency of each module is adjustable, but the three channels share the same clock, while the duty cycle can be adjusted independently. Therefore, channels 0, 1, and 2 output the same frequency, and channels 3, 4, and 5 also output the same frequency.**

### 2.7.2 Program Execution and Download

Find the **PWM.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.7.3 Program Outcome

The buzzer emits sounds at different frequencies in sequence, starting with a low frequency and then gradually increasing the frequency from 200 Hz to 1000 Hz, producing a progressively higher-pitched sound.

### 2.7.4 Program Analysis

- **Configure PWM1 Function**

```
from machine import Pin, PWM
from machine import FPIOA
import time

fpioa = FPIOA()
fpioa.set_function(43, FPIOA.PWM1) 
```

1)  The `fpioa = FPIOA()` creates an FPIOA to configure pin functions.

2)  The `fpioa.set_function(43, FPIOA.PWM1)` configures pin43 as PWM1 function to output the PWM signal to this pin for controlling the buzzer.

- **Buzzer PWM Object**

```
Beep = PWM(1)      # Create PWM channel 1 object
Beep.freq(200)     # Set frequency to 200 Hz
Beep.duty(50)      # Set 50% duty cycle, then buzzer sounds
```

1)  `Beep = PWM(1) `: Specify PWM output channel as 1.
2)  `Beep.freq(200)` : Set PWM output frequency to 200 Hz, meaning the buzzer vibrates 200 times per second.
3)  `Beep.duty(50)`: Set duty cycle to 50%, meaning the signal high time and low time each account for 50%.

* **Change Buzzer Frequency**

```
time.sleep(1)

Beep.freq(400)
time.sleep(1)

Beep.freq(600)
time.sleep(1)

Beep.freq(800)
time.sleep(1)

Beep.freq(1000)
time.sleep(1)

Beep.duty(0)

```
1) The `Beep.freq(400)` sets the buzzer frequency to 400 Hz. Then the buzzer emits a 400 Hz tone. The `time.sleep(1)` is used to pause for 1 second.
2) Next, the program sets the frequency to 400 Hz, 600 Hz, 800 Hz, and 1000 Hz respectively. Pause for 1 second after each setting allows to hear the buzzer tones at different frequencies.
3) Finally, `Beep.duty(0)` disables the PWM output. This stops the buzzer from sounding.



## 2.8 RTC

### 2.8.1 Experiment Overview

This experiment demonstrates how to use the RTC real-time clock function on the WonderMK vision module to get and set the system time. The program first instantiates a `RTC` object, then calls `rtc.datetime()` to read and print the current time information. After that,  the `rtc.init(...)` method sets a new date and time. In this example, the set time is February 28, 2024 at 23:59:00 with a weekday parameter of 2.

This experiment introduces the basic usage flow of the RTC and the representation of time parameters such as date, day of the week, hour, minute, and second in the program. The RTC is commonly used in scenarios requiring timestamp recording, scheduled task execution, and log time information generation. It is one of the common basic functions in embedded systems.

> [!NOTE]
>
> **The WonderMK vision module provides an RTC real-time clock module for setting and obtaining the current system time.**

### 2.8.2 Program Execution and Download

Locate the **RTC.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [2.1 Program Download](#anther2.1).

### 2.8.3 Program Outcome

After the code runs, the current RTC time information is printed on the terminal.

<img class="common_img" src="../_static/media/chapter_2/section_8/media/image12.png"  />

### 2.8.4 Program Analysis

```
from machine import RTC

# Instantiate RTC
rtc = RTC()
# Get Current Time
print(rtc.datetime())
# Set Current Time
rtc.init((2024, 2, 28, 2, 23, 59, 0, 0))
```

1)  The `rtc = RTC()` is used for easy access to RTC Functions.
1) The `datetime()` method returns the current system time. The return format is (year, month, day, weekday, hour, minute, second, microsecond).

3) The `init()` method is called to update and set the current time. The passed tuple parameters include year, month, day, day of the week, hour, minute, second, and microsecond.



## 2.9 WDT

### 2.9.1 Experiment Overview

This experiment demonstrates how to use the WDT (watchdog timer) on the WonderMK vision module. After the program starts the watchdog, it prints a count every 1 second for the first 3 seconds and calls `wdt.feed()` to feed the watchdog, indicating normal program operation. Then the program enters an infinite loop and stops feeding the watchdog. When the watchdog timeout period is exceeded, the system automatically resets.

This experiment introduces the basic principle of the watchdog timer for monitoring program operation status and automatically restarting the system when a program exception occurs.

> [!NOTE]
>
> **The WonderMK vision module integrates two WDT hardware modules to ensure system restart when the application crashes and enters an unrecoverable state. After the WDT is started, if the hardware does not perform a periodic watchdog feed during operation, the system will automatically reset upon timeout.**

### 2.9.2 Program Execution and Download

Find the **WDT.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.9.3 Program Outcome

After running the code, the program prints 0, 1, 2 and then stops feeding the watchdog. After about 3 seconds, a reset occurs and the IDE connection is disconnected.

<img class="common_img" src="../_static/media/chapter_2/section_9/media/image12.png"  />

### 2.9.4 Program Analysis

```
from machine import WDT
import time


wdt = WDT(1,3)

for i in range(3):

    time.sleep(1)
    print(i)

    wdt.feed()
while True:

    time.sleep(0.01)
```

1. The `wdt = WDT(id,timeout)` takes two parameters:  `id` refers to watchdog number and `timeout` means timeout in seconds. In this example, the watchdog id is set to 1 and the timeout is set to 3. A watchdog object is created. The WonderMK vision module has two watchdogs: CPU0 and CPU1. The CPU0 (small core 800M) uses watchdog0 while CPU1 (large core 1.6G) uses watchdog1. Since CanMV RTOS uses only CPU1, only watchdog1 is available.

2. The `wdt.feed()` watchdog feeding method is invoked to reset the WDT timer and prevent a timeout restart. Stop calling the `wdt1.feed()` watchdog feeding method triggers a timeout restart.



## 2.10 TIMER

### 2.10.1 Experiment Overview

This experiment demonstrates how to combine a Timer and PWM to control a buzzer for periodic on and off operation on the WonderMK vision module. The program maps GPIO43 as PWM1 output and sets the buzzer PWM frequency to 1000 Hz. Then a 1 Hz periodic timer is created. In the timer callback function, the buzzer duty cycle is continuously toggled, switching the buzzer between on and off every 1 second.

This experiment introduces the basic usage of timer callbacks and how to control a buzzer output using PWM.

> [!NOTE]
>
> **The WonderMK vision module contains six Timer hardware modules internally, with a minimum timing period of 1 μs.**

### 2.10.2 Program Execution and Download

Find the **TIMER.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.10.3 Program Outcome

The Timer is used to make the buzzer beep once per second periodically.

### 2.10.4 Program Analysis

* **Initialize Pins**

```
from machine import Pin, Timer, PWM, FPIOA

# Initialize FPIOA
fpioa = FPIOA()
fpioa.set_function(43, FPIOA.PWM1)   # Map GPIO43 to PWM1
```

The  `fpioa.set_function(43, FPIOA.PWM1)` sets IO43 to PWM function for buzzer to use.

* **Create a Buzzer Object**

```
Beep = PWM(1)
Beep.freq(1000)    # Set buzzer frequency to 1000 Hz
Beep.duty(0)       # Initially silent
```

The `Beep = PWM(1)` creates a Buzzer object and points to PWM(1).

* **Create Timer Callback Task**

```
# Timer callback, toggle buzzer state
def beep_toggle(timer):
    global beep_state
    beep_state = not beep_state
    if beep_state:
        Beep.duty(50)   # 50% duty cycle, buzzer sounds
    else:
        Beep.duty(0)    # Buzzer off
```

1. The inversion variable `global beep_state` is defined.

2) The `beep_state = not beep_state` is used to toggle variable state.

3) The `Beep.duty()` sets the buzzer duty cycle.

* **Create a Software Timer**

```
# Create a software timer with a 1 Hz period, periodically calling led_toggle
tim = Timer(-1)
tim.init(freq=1, mode=Timer.PERIODIC, callback=led_toggle)
```

1) The `Tim = Timer(-1)` creates a timer.

2) The `init(freq=1, mode=Timer.PERIODIC, callback=led_toggle)` sets the virtual software timer to -1.

3) The 1 Hz period is set with a periodic mode. The function `led_toggle` is automatically called every 1 s.



## 2.11 FFT

### 2.11.1 Experiment Overview

This experiment uses the WonderMK vision module to demonstrate how to perform frequency analysis on a signal using the FFT feature in MicroPython. The program first generates a set of simulated signal data composed of multiple cosine waves with different frequencies and amplitudes. Then the program performs an FFT operation on this data to convert the original signal from time domain variation to frequency domain distribution. Through this experiment, the frequency components contained in the signal and the most prominent frequency component can be observed. The basic function of FFT is learned and understood: decompose a complex signal to analyze its frequency components.

> [!NOTE]
>
> **The FFT (Fast Fourier Transform) module performs a Fourier transform on input data and returns the corresponding frequency amplitudes. Through FFT operation, a time domain signal is converted into a frequency domain signal, facilitating analysis of the signal frequency components.**

### 2.11.2 Program Execution and Download

Find the **FFT.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.11.3 Program Outcome

After the program runs, the terminal prints the original sampled data, the converted array data, the FFT conversion result, the amplitude at each frequency point, and the frequency value corresponding to each frequency point. These outputs show that the original mixed signal is decomposed into different frequency components after FFT. Frequency points with larger amplitudes indicate a more significant proportion of that frequency in the original signal.

<img class="common_img" src="../_static/media/chapter_2/section_9/media/image28.png"  />

### 2.11.4 Program Analysis

```
from machine import FFT
import array
import math
from ulab import numpy as np

PI = 3.14159265358979323846264338327950288419716939937510

rx = []

# Print list data by line with default 15 items per line
def print_list_by_line(data, count=15):
    for i in range(0, len(data), count):
        print(data[i:i + count])

def input_data():
    for i in range(64):
        data0 = 10 * math.cos(2 * PI * i / 64)
        data1 = 20 * math.cos(2 * 2 * PI * i / 64)
        data2 = 30 * math.cos(3 * 2 * PI * i / 64)
        data3 = 0.2 * math.cos(4 * 2 * PI * i / 64)
        data4 = 1000 * math.cos(5 * 2 * PI * i / 64)
        rx.append(int(data0 + data1 + data2 + data3 + data4))

input_data()  # Initialize data for FFT processing by the form of a list
print("Raw sampling data:")
print_list_by_line(rx)

data = np.array(rx, dtype=np.uint16) # Convert the list data to array data
print("Converted array data:")
print_list_by_line(data)

fft1 = FFT(data, 64, 0x555)  # Create an FFT object with 64 computation points and an offset of 0x555
res = fft1.run()  # Get the FFT transformed data
print("FFT transformed data:")
print_list_by_line(res)

res = fft1.amplitude(res)  # Get the amplitude at each frequency point
print("Amplitude at each frequency point:")
print_list_by_line(res)

res = fft1.freq(64, 38400)  # Get frequency values for all frequency points
print("Frequency values corresponding to each frequency point:")
print_list_by_line(res)
```

- **Import Modules**

```
from machine import FFT
import array
import math
from ulab import numpy as np
```
1)  `machine.FFT`: Import the Core FFT processing module.

2)  `array, math`: Used for array operations and mathematical calculations.

3)  `ulab.numpy as np`: Import the ulab library.

* **Print List Data in Separate Lines**

```
# By default, print 15 data items per line.
def print_list_by_line(data, count=15):
    for i in range(0, len(data), count):
        print(data[i:i + count])
```

* **Generate Test Signal**

```
def input_data():
    for i in range(64):
        data0 = 10 * math.cos(2 * PI * i / 64)
        data1 = 20 * math.cos(2 * 2 * PI * i / 64)
        data2 = 30 * math.cos(3 * 2 * PI * i / 64)
        data3 = 0.2 * math.cos(4 * 2 * PI * i / 64)
        data4 = 1000 * math.cos(5 * 2 * PI * i / 64)
        rx.append(int(data0 + data1 + data2 + data3 + data4))
```
1) The function `input_data()` generates 64 data points through a `for loop` to simulate a sampling process. At each step of the loop, it calculates the values of five cosine waves with different frequencies and amplitudes and sums them.

2)  The `rx.append()` stores the sum of the five superimposed waveforms after rounding into the list `rx`. The final `rx` contains composite waveform data of 64 points.

- **Data Preparation**

```
input_data()  # Initialize data for FFT, list type
print(rx)

data = np.array(rx, dtype=np.uint16)  # Convert list data to array
print(data)
```
The FFT module requires data in this format of list for efficient computation. The `dtype=np.uint16` specifies the data type of each element in the array as a 16-bit unsigned integer.

- **FFT Calculation and Result Acquisition**

```
fft1 = FFT(data, 64, 0x555)  # Create an FFT object with 64 operation points and offset 0x555
res = fft1.run()  # Get the FFT transformed data
print(res)

res = fft1.amplitude(res)  # Get the amplitude at each frequency point
print(res)

res = fft1.freq(64, 38400)  # Get frequency values for all frequency points
print(res)

```

1. `fft1 = FFT(data, 64, 0x555)`: Create an FFT Object.

2. `data`: Input signal data.

3. 64: FFT points, which must match the number of input data points.

4. 0x555: An offset. In signal processing, a DC offset is sometimes added to the original signal to prevent an excessive DC component at 0 Hz from affecting observation or subsequent processing. 

5. `res = fft1.run()`: Perform the FFT transformation. The transformed complex-valued result is now stored in the `res` variable.

6. `print(res)`: Print the direct output result of the FFT transform. 

7. `res = fft1.amplitude(res)`: Calculates the amplitude. This function receives the complex-valued result of the `run()` method and calculates the amplitude for each frequency point.

8. `res = fft1.freq(64, 38400)`: Calculate Frequency. This function calculates the actual physical frequency corresponding to each amplitude point based on the FFT size of 64 and the sampling rate.

   

## 2.12 SHA256 Hash 

### 2.12.1 Experiment Overview

This experiment demonstrates how to use `uhashlib` module on the WonderMK vision module for SHA256 hash calculation. The program tests two methods: inputting complete data at once and calling `update()` multiple times to input data in segments. The computed digest value is then compared with a preset standard hash value, and the comparison result is printed.

This experiment introduces the basic usage of the SHA256 digest algorithm and the role of `update()` and `digest()` in the hash calculation process.

> [!NOTE]
>
> **The WonderMK vision module integrates a SHA256 acceleration unit that supports efficient SHA256 hash calculation through the `uhashlib` module.**

### 2.12.2 Program Execution and Download

Find the **SHA256.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.12.3 Program Outcome

The result reveals that the calculated SHA256 hash value by calling `update（）` function twice is correct and matches the expected result. This code verifies that `uhashlib.sha256()` supports updating message data multiple times and then computing the hash in a single operation.

<img class="common_img" src="../_static/media/chapter_2/section_12/media/image12.png"  />

### 2.12.4 Program Analysis

```
import uhashlib

print('###################### SHA256 Test ##############################')
print('********************** Test-1: Only Call update() Once ******************')

# Initialize the sha256 object
obj = uhashlib.sha256()
# Input the message
msg = b'\x45\x11\x01\x25\x0e\xc6\xf2\x66\x52\x24\x9d\x59\xdc\x97\x4b\x73\x61\xd5\x71\xa8\x10\x1c\xdf\xd3\x6a\xba\x3b\x58\x54\xd3\xae\x08\x6b\x5f\xdd\x45\x97\x72\x1b\x66\xe3\xc0\xdc\x5d\x8c\x60\x6d\x96\x57\xd0\xe3\x23\x28\x3a\x52\x17\xd1\xf5\x3f\x2f\x28\x4f\x57\xb8'
# Standard hash value
dgst0 = b'\x1a\xaa\xf9\x28\x5a\xf9\x45\xb8\xa9\x7c\xf1\x4f\x86\x9b\x18\x90\x14\xc3\x84\xf3\xc7\xc2\xb7\xd2\xdf\x8a\x97\x13\xbf\xfe\x0b\xf1'
# Update the message to the hardware IP
obj.update(msg)
# Calculate the hash value
dgst = obj.digest()
print(dgst0 == dgst)
print('********************** Test-2: Call update() Twice ******************')
dgst0 = b'\x93\x6a\x18\x5c\xaa\xa2\x66\xbb\x9c\xbe\x98\x1e\x9e\x05\xcb\x78\xcd\x73\x2b\x0b\x32\x80\xeb\x94\x44\x12\xbb\x6f\x8f\x8f\x07\xaf'
obj = uhashlib.sha256()
# Update the message to the hardware multiple times
obj.update(b'hello')
obj.update(b'world')
dgst = obj.digest()
```
* **Call the First update()**

```
print('********************** Test-1: Only Call update() Once ******************')
# Initialize the sha256 object
obj = uhashlib.sha256()
# Input the message
msg = b'\x45\x11\x01\x25\x0e\xc6\xf2\x66\x52\x24\x9d\x59\xdc\x97\x4b\x73\x61\xd5\x71\xa8\x10\x1c\xdf\xd3\x6a\xba\x3b\x58\x54\xd3\xae\x08\x6b\x5f\xdd\x45\x97\x72\x1b\x66\xe3\xc0\xdc\x5d\x8c\x60\x6d\x96\x57\xd0\xe3\x23\x28\x3a\x52\x17\xd1\xf5\x3f\x2f\x28\x4f\x57\xb8'
# Standard hash value
dgst0 = b'\x1a\xaa\xf9\x28\x5a\xf9\x45\xb8\xa9\x7c\xf1\x4f\x86\x9b\x18\x90\x14\xc3\x84\xf3\xc7\xc2\xb7\xd2\xdf\x8a\x97\x13\xbf\xfe\x0b\xf1'
# Update the message to the hardware IP
obj.update(msg)
# Calculate the hash value
dgst = obj.digest()
print(dgst0 == dgst)
# print(binascii.hexlify(dgst))
```

1)  A SHA256 hash object `obj` is created.

2) The `obj.digest()` function is called to calculate the message hash value.

3) The `dgst` value is used to compare with the expected hash value `dgst0` to check for consistency.

* **Call update() Twice**

```
print('********************** Test-2: Call update() Twice ******************')
dgst0 = b'\x93\x6a\x18\x5c\xaa\xa2\x66\xbb\x9c\xbe\x98\x1e\x9e\x05\xcb\x78\xcd\x73\x2b\x0b\x32\x80\xeb\x94\x44\x12\xbb\x6f\x8f\x8f\x07\xaf'
obj = uhashlib.sha256()
# Update the message to the hardware multiple times
obj.update(b'hello')
obj.update(b'world')
dgst = obj.digest()
print(dgst0 == dgst)
```

1)  A SHA256 hash object was recreated.
2)  The `digest()` function is called to obtain the hash value.
3)  The `dgst` value is used to compare with the expected hash value `dgst0`.

## 2.13 AES Encryption

### 2.13.1 Experiment Overview

This experiment demonstrates how to use `ucryptolib` for AES encryption and decryption on the WonderMK vision module. The program first defines the key, initialization vector, and plaintext data to be encrypted. Since AES processes data in 16-byte blocks, the plaintext is padded before encryption. Next, the padded data is encrypted using the AES mode. Then, the same key and initialization vector are used to decrypt the ciphertext, and the padding bytes are removed. After that, the decryption result is compared with the original plaintext to verify consistency.

This experiment introduces the basic flow of AES symmetric encryption and the relationships among the key, initialization vector, plaintext padding, encryption, and decryption.

> [!NOTE]
>
> **The WonderMK vision module integrates a built-in encryption and decryption algorithm accelerator that supports AES algorithm encryption and decryption operations.**

### 2.13.2 Program Execution and Download

Locate the **AES_GCM.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.13.3 Program Outcome

The program uses the AES algorithm to encrypt plaintext. Padding and unpadding are applied to meet the AES data length requirement. Encryption and decryption operations are then performed to verify the correctness of the AES encryption and decryption process.

<img class="common_img" src="../_static/media/chapter_2/section_13/media/image12.png"  />

### 2.13.4 Program Analysis

* **Data Padding and Depadding**

```
def pad(data):
    n = 16 - (len(data) % 16)
    return data + bytes([0]*n)
    
def unpad(data):
    # Remove trailing zeros. This is a simple method and not suitable for all scenarios. It is used as an example.
    return data.rstrip(b'\x00')
```
1) The AES encryption algorithm requires the input data length to be a multiple of 16 bytes. Therefore, when the plaintext length is not a multiple of 16 bytes, padding is required.

2) The `n = 16 - (len(data) % 16)` calculates the number of bytes needed to make the data length a multiple of 16.

3)  The `data + bytes([0]*n) ` appends n `0x00` bytes to the end of the plaintext data to meet the length requirement of the AES algorithm.

4) During decryption, the decrypted data may contain padding bytes `0x00` at the end of the original data. The `unpad()` function is defined to remove these extra bytes to restore the original data. Inside the function, `rstrip(b'x00') ` removes all `0x00` bytes at the end of the data. This is the reverse operation of padding.

* **AES Encryption**

```
crypto = ucryptolib.aes(aes[0].key, 1, aes[0].iv)

ct = crypto.encrypt(pt_padded)
print('Ciphertext:', ct)
```

The `ucryptolib.aes()` function achieves the encryption operation by taking these parameters: the key, encryption mode where `1` indicates ECB mode, and the initialization vector `iv`. Then `crypto.encrypt(pt_padded) ` encrypts the padded plaintext and returns the ciphertext `ct`.

* **Decryption and Verification**

```
crypto_dec = ucryptolib.aes(aes[0].key, 1, aes[0].iv)
pt_dec_padded = crypto_dec.decrypt(ct)

pt_dec = unpad(pt_dec_padded)

print('Decrypted plaintext:', pt_dec)
print('Match status:', pt_dec == pt)
```

1. The `decrypt` method decrypt the cipher text. The decrypted data contains padding bytes removed by `unpad`.  The `ucryptolib.aes(aes\[0\].key, 1, aes[0].iv)` method creates a decryption object with the same key, mode, and initialization vector as encryption process.

2. The `crypto_dec.decrypt(ct)` decrypts the cipher text `ct` and returns the decrypted data `pt_dec_padded`. The data length may be a multiple of 16 but includes padding bytes.

3. The `unpad(pt_dec_padded)` removes the `0x00` padding bytes at the end of the decrypted data to obtain the original plaintext `pt_dec`.

4. The `pt_dec == pt` is used to verify whether the decrypted data matches the original plaintext. If they match, the encryption and decryption process is successful and `True` is output. Otherwise, `False` is output.

## 2.14 Multithreading

### 2.14.1 Experiment Overview

This experiment demonstrates how to create and run multiple threads on the WonderMK vision module using the `_thread` module. The program defines a thread function `func()`. Each thread prints its own name in a loop and delays for 1 second. Then thread 1 and thread 2 are created separately to run simultaneously. The main program keeps running through a low-delay loop.

This experiment introduces the basic method of creating multiple threads, the approach for passing parameters to thread functions, and the effect of concurrent task execution.

### 2.14.2 Program Execution and Download

Locate the **thread.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder located in the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.14.3 Program Outcome

Two threads work in parallel. Each thread prints a message once per second in its own loop: Thread 1 prints `hello 1` every 1 second and thread 2 prints `hello 2` every 1 second.

<img class="common_img" src="../_static/media/chapter_2/section_14/media/image12.png"  />

### 2.14.4 Program Analysis

*   **Import Module**

```
import _thread # Import the thread module 
import time
```

This two lines of code import the thread module and the time module.

* **Create Thread Function**

```
# Thread function
def func(name):
    while True:
        print("hello {}".format(name))
        time.sleep(1)

_thread.start_new_thread(func,("1",)) # Start thread 1, the argument must be a tuple
_thread.start_new_thread(func,("2",)) # Start thread 2, the argument must be a tuple
```
1)  `thread.start_new_thread(func, ("1",))`: This line of code starts a new thread and calls the `func()` function.

2)  The `func()` accepts a parameter `name`  and enters an infinite loop.

3) In each loop, `print("hello {}".format(name))` outputs a message displaying the value corresponding to the argument `name`, such as `hello 1` or `hello 2`.

## 2.15 File Read and Write 

### 2.15.1 Experiment Overview

This experiment demonstrates how to perform basic read and write operations on an SD card file using Python in the WonderMK vision module. The program creates a text file named **data_log.txt** in the **sdcard** directory, writes the string hello hiwonder into it, then opens the file again to read and print the content. This experiment helps to learn how to use file paths, the process of writing and reading text files, and the role of the `with open(...)`  structure in file operations. The with statement automatically closes the file after reading and writing operations are finished, thus preventing incomplete data saving or file resource occupation caused by forgetting to close the file.

> [!NOTE]
>
> **Before the experiment, ensure the module is properly inserted and the SD card is mounted. Otherwise, the /sdcard/data_log.txt path may be inaccessible, causing a file open failure error in the program. When opening a file in write mode `'w'`, if the target file already exists, its original content is cleared and rewritten. Therefore, do not use important data files directly in this experiment. Keep the file path and name correct. During the experiment, do not remove the SD card while the program is writing to a file to avoid file corruption or data loss.**

### 2.15.2 Program Execution and Download

Locate the **File_read_and_write.py** file in the [Source Code](https://drive.google.com/drive/folders/1_9l_V9CRXzLDsmWHNAe9EQ6U6Nj1HYRk?usp=sharing) folder under the same directory as this document. For detailed download steps, refer to [Section 2.1 Program Download](#anther2.1).

### 2.15.3 Program Outcome

After running the code, the serial terminal prints the file content. Then open the CanMV drive and  locate the created **data_log.txt** file in the **sdcard** directory. Note that this file's content is the written `hello hiwonder`. In addition to .txt,  writing is supported for any file extension, such as .json, .csv, or files without an extension.

<img class="common_img" src="../_static/media/chapter_2/section_15/media/image12.png"  />

<img class="common_img" src="../_static/media/chapter_2/section_15/media/image13.png"  />

### 2.15.4 Program Analysis

* **Write File Operation**

```
file_path = '/sdcard/data_log.txt'

# Write a file by using the with statement to automatically close the file.
with open(file_path, 'w') as f:
    f.write('hello hiwonder')
```

First, the file path is defined. Then the `open()` function opens the file at the specified path in the `'w'` write mode. If the file does not exist, it is automatically created. If the file already exists, the file content is cleared and rewritten in the `'w'` mode.

- **Read File Operation**

```
# Read a file by using the with statement to automatically close the file.
with open(file_path, 'r') as f:
    content = f.read()
    print(content)
```

This line of code uses the `open()` function again to open the file in the `'r'` read mode.  Through `content = f.read()`, the file content is stored in the variable `content`.  The `f.read()` function returns all text in the file as a single string. Then the text is printed.