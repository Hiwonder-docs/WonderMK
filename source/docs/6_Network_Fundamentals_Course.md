# 6. Network Fundamentals Course


<p id ="anther6.1"></p>

## 6.1 Program Download (Must Read)

### 6.1.1 Preparation

* **Module Connection**

1) Connect the WonderMK vision module to a PC using a Type-C cable as shown in the following figure.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image1.png" width="500px"  />

2. Double-click CanMV IDE K230 to open it.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image3.png"  />

3) Click the connection button at the lower left corner.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image4.png"  />

4) After successful connection, the icon in the lower left of the CanMV IDE software changes to the icon shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image5.png"  />

If the connection exceeds 10 seconds, it is considered a connection failure. Click the cancel button to display the following pop-up window, then click **OK**. Recheck the connection.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image6.png"  />

### 6.1.2 Program Execution and Download

The WonderMK vision module program has two operation modes: online operation and offline operation. The following uses the program **FPIOA.py** as an example.

**Online operation**:
Connect the device, then drag the script to the CanMV IDE K230 code editing area. Next, click the run button <img   src="../_static/media/chapter_2/section_1/media/image7.png"   class="inline-icon" />  at the bottom left corner to run the program online, as shown below.

> [!Note]
>
> **If the above program runs, the program will be lost after disconnection or shutdown and will not be saved to the vision module.**

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image8.png"  />

**Offline operation:**

1. After connecting, drag the script to the CanMV IDE K230 code editing area. Click **Tools** on the toolbar and select **Save open script to CanMV Board (as main.py)** as shown below.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image9.png"  />

2. Then click **Yes**.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image10.png"  />

3. After a successful write, a prompt appears. Click **OK** to save the MicroPython file to the WonderMK vision module.

<img class="common_img" src="../_static/media/chapter_2/section_1/media/image11.png"  />

With this download method, the WonderMK vision module will run the MicroPython file after power-on, enabling offline operation without connection.



## 6.2 WiFi Connection

### 6.2.1 Experiment Overview

This experiment utilizes the MicroPython network library to enable automatic connection of the device to a specified WiFi hotspot. By configuring the wireless network name and password, the program controls the development board to connect to the local area network in STA mode and performs connection status detection and timeout handling during the process.

> [!Note]
>
> **The WiFi information in the sample code must be modified according to the actual situation before running the program.**

### 6.2.2 Program Execution and Download

Locate the **02_WIFI.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.2.3 Program Outcome

After the program runs, WonderMK vision module automatically attempts to connect to the configured WiFi network. The serial terminal displays the connection progress. Upon successful connection, the device outputs the obtained IP address, subnet mask, gateway, and DNS information. If the connection fails or times out, corresponding error messages are displayed.

<img class="common_img" src="../_static/media/chapter_6/section_2/media/image17.png"  />

### 6.2.4 Program Analysis

1. This section of code imports libraries for network communication and time. Among these modules, the `network` controls the wireless network interface, `socket` reserves interfaces for future network communication, `time` implements connection timeout timing.

```python
import network
import socket
import time
```

2. This function `client()` is the core of the overall program, used for WiFi connection process control including network initialization, connection attempt, timeout judgment, and connection result output.

```python
def client():

    # Fill in WiFi information, modify according to actual conditions.
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"
    # Initialize WLAN interface as STA mode.
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timeout! Please check SSID, password or signal strength.")
                return
            time.sleep(1)

    # Ensure connection and obtain IP address.
    if wlan.isconnected():
        print("WiFi connected successfully!")
        # Print network information (IP, subnet mask, gateway, DNS)
        print("Network info:", wlan.ifconfig())
    else:
        print("WiFi connection failed.")
        return
```

3. This section is the judgment statement for the main program entry. When the script is run directly, the `client()` function is executed, thereby starting the entire WiFi connection process.

```python
# Main program entry
if __name__ == "__main__":
    client()
```

## 6.3 TCP_Client 

### 6.3.1 Experiment Overview

This experiment is based on the MicroPython network library. It implements the WonderMK vision module as a client to connect to a local area network via WiFi and uses the TCP protocol to actively connect to a server for data transmission.

### 6.3.2 Program Execution and Download

Locate the **03_TCP-Client.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.3.3 Tool Preparation

1. First modify the WiFi name and password in the program according to the actual situation and connect the computer to that WiFi. For example, set both the WiFi name and password to "hiwonder".

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image29.png"  />

2. After successful connection, simultaneously press and hold **Win + R** then enter **cmd** to open the Windows terminal. Enter the **ipconfig** command, locate the **IPv4 Address** in **Wireless LAN adapter WLAN**, and select that IP address in the Network Debug Assistant.

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image31.png"  />

3. In [2. Softwares\2.6 Network Debugging Assistant](https://store.hiwonder.com.cn/tool/Network_Debugging_Assistant/NetAssist.exe), double-click **NetAssist.exe** to open the network debugging assistant tool.

   <img class="common_img" src="../_static/media/chapter_6/section_4/media/image14.png"  />

4. After opening Network Debug Assistant, make selections according to the annotations in the following figure, and then modify the corresponding server IP and port number in the program. After successful modification, run the program.

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image30.png"  />

### 6.3.4 Program Outcome

After successful execution, the program prints its own network information and the server's network information, then sends data to the server. The Network Debug Assistant receives and prints the data. After all data is sent, the program terminates execution and disconnects the TCP connection.

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image32.png"  />

### 6.3.5 Program Analysis

1. This section of code primarily imports the `network`, `socket` and `time` modules required for program operation. These modules are used to implement WiFi connection, TCP communication and delay control functions.

```python
import network
import socket
import time
```

2. The main function `client()` is defined here to encapsulate the entire WiFi connection and TCP communication flow for unified invocation by the main program.

```python
def client():
```

3. This code is used to configure the WiFi name and password required for connection, initialize the wireless network card to STA mode, and activate the network interface in preparation for subsequent network access.

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
```

4. This section is used to detect whether the device is already connected to WiFi. If not connected, it starts attempting to connect and sets a 15-second timeout mechanism to prevent the program from hanging due to network anomalies.

```python
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timeout! Please check the SSID, password or signal strength.")
                return
            time.sleep(1)
```

5. After confirming successful WiFi connection, the program prints the current network information including IP address, subnet mask, gateway and DNS for debugging to verify network status. If connection is still not successful, the program exits the function.

```python
    if wlan.isconnected():
        print("WiFi connected successfully！")
        print("Network information:", wlan.ifconfig())
    else:
        print("WiFi connection failed.")
        return
```

6. This line of code creates a TCP socket object using the IPv4 address family and stream transmission mode to prepare for establishing a connection with the server.

```python
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM, 0)
```

7. Here, the server IP address and port number are converted into connectable address information through `getaddrinfo` and the target server address is printed. If parsing fails, an error is output and the program is terminated.

```python
    try:
        ai = socket.getaddrinfo("192.168.10.233", 8080)
        addr = ai[0][-1]
        print("Target server address:", addr)
    except OSError as e:
        print(f"Failed to acquire address info: {e}")
        return
```

8. This code attempts to establish a TCP connection with the server. If the connection fails, it closes the socket and outputs an error message.

```python
    try:
        s.connect(addr)
        print("Successfully connected to the server.")
    except OSError as e:
        s.close()
        print(f"Server connection error: {e}")
        return
```

9. The `for` loop sends 10 string data items to the server, each containing an index number, and adds a 0.2-second delay after each transmission to prevent network congestion caused by overly fast sending.

```python
    for i in range(10):
        message = "hiwonder k230 tcp {0} \r\n".format(i)
        print("Sending -> ", message.strip())
        s.write(message.encode('utf-8'))
        time.sleep(0.2)
```

10. After data transmission is complete, a 1-second delay ensures all data is transmitted. Then the socket is closed and an ending prompt is output to release network resources.

```python
    time.sleep(1)
    s.close()
    print("end")
```

11. This code is the main program entry judgment. When the script is run directly, the `client()` function is called to start the entire network communication flow.

```python
if __name__ == "__main__":
    client()
```

## 6.4 TCP_Server

### 6.4.1 Experiment Overview

This experiment implements the WonderMK TCP server function based on MicroPython. After connecting to a local area network via WiFi, it listens on a specified port, accepts client connection requests, sends string data with sequential numbering, and simultaneously receives data from the client and responds briefly.

### 6.4.2 Program Execution and Download

Locate the **04_TCP-Server.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.4.3 Tool Preparation

1. First modify the WiFi name and password in the program according to the actual situation, and then connect the computer to this WiFi. For example, set both the WiFi name and password to "hiwonder".


<img class="common_img" src="../_static/media/chapter_6/section_3/media/image29.png"  />

2. After the program runs, the terminal prints the IP address and port number of the WonderMK vision module acting as the server.

<img class="common_img" src="../_static/media/chapter_6/section_4/media/image29.png"  />

3. In [2. Softwares\2.6 Network Debugging Assistant](https://store.hiwonder.com.cn/tool/Network_Debugging_Assistant/NetAssist.exe), double-click **NetAssist.exe** to open the network debugging assistant tool.

<img class="common_img" src="../_static/media/chapter_6/section_4/media/image14.png"  />

4. Follow the operations as indicated in the diagram below. Enter the IP address printed by the terminal after the program executes.

<img class="common_img" src="../_static/media/chapter_6/section_4/media/image30.png"  />

### 6.4.4 Program Outcome

After program execution, a message sent from the Network Debug Assistant client to the vision module server is printed on the terminal and then echoed back to the client.

<img class="common_img" src="../_static/media/chapter_6/section_4/media/image31.png"  />

### 6.4.5 Program Analysis

1. The program imports the required modules, including `socket` for TCP communication, `network` for WiFi connection, `time` for delay control, and defines `CONTENT` for the message template sent to the client.

```python
import socket
import network
import time

CONTENT = b"""
Hello #%d from k230 canmv MicroPython!
"""
```

2. The main function `server()` is defined to encapsulate the entire WiFi connection and TCP service workflow for direct invocation and clear program structure.

```python
def server():
```

3. The program configures Wi-Fi information and initializes the WLAN interface to STA client mode.  If WiFi is not connected, it attempts to connect and wait in a loop until the connection succeeds.

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"

    wlan = network.WLAN(network.STA_IF)
    if not wlan.isconnected():
        print('Connecting to Wifi network...')
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        while not wlan.isconnected():
            print('.')
            time.sleep_ms(500)
```

4. The program obtains the device IP address and prints complete network information for debugging and confirming successful network connection.

```python
    ip = wlan.ifconfig()[0]
    print('Network connected, IP configuration:', wlan.ifconfig())
```

5. The program Initializes the `counter`, creates a TCP socket, sets `SO_REUSEADDR` to allow port reuse, binds to the device IP and port `8080`, and starts listening for up to 5 client connections.

```python
    counter = 1
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM, 0)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    ai = socket.getaddrinfo(ip, 8080)
    addr = ai[0][-1]
    s.bind(addr)
    s.listen(5)
    print("TCP server started on %s Port:%d\n"" % (ip, 8080))
```

6. The program uses the `while` loop to handle client connections. When the value of `counter` does not exceed 10, the program accepts client requests in a loop, processing one client at a time.

```python
    while counter <= 10:
        client_sock = None
        try:
            res = s.accept()
            client_sock = res[0]
            client_addr = res[1]
            print("Client address:", client_addr)
```

7. The program sets the client socket to non-blocking mode and sends a welcome message with the current counter number to the client.

```python
            client_sock.setblocking(False)
            client_stream = client_sock
            client_stream.write(CONTENT % counter)
```

8. The inner loop `while True` is used to process client data reception. If data is received, the program prints and echoes it back. If a message containing `end` is received, the program closes the current client connection.

```python
            while True:
                h = None
                try:
                    h = client_stream.read()
                except OSError as e:
                    if e.args[0] != 11:
                        print("Error reading data:", e)
                        break

                if h and h != b"":
                    print("Message received:", h)
                    client_stream.write("recv :%s" % h)
                    if b"end" in h:
                        print("Client requests connection closure.")
                        break

                time.sleep_ms(100)
```

9. After each successful client connection is handled, the value of `counter` increments by 1 and the loop continues to process the next client. If a non-blocking error occurs, a delay is introduced and the attempt is retried. Otherwise, a fatal error is output and the program exits.

```python
            counter += 1

        except OSError as e:
            if e.args[0] == 11:
                time.sleep_ms(200)
                continue
            else:
                print("Server encountered a serious error:", e)
                break
```

10. Regardless of whether client processing succeeds or an exception occurs, the program closes the client socket and releases resources in the `finally` statement.

```python
        finally:
            if client_sock:
                client_sock.close()
```

11. When the counter reaches the maximum value of 10 connections, the print server closes the prompt and closes the server socket.

```python
    print("The server has reached the maximum connection limit and will be closed soon!")
    s.close()
```

12. The program calls the `server()` function to start the TCP server.

```python
server()
```

## 6.5 UDP_Client

### 6.5.1 Experiment Overview

This experiment implements the UDP client function of the WonderMK vision module based on MicroPython. After the device connects to the local area network via WiFi, it sends message data to a specified service port using the UDP protocol, achieving simple one-way communication.

### 6.5.2 Program Execution and Download

Locate the **05_UDP-Client.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.5.3 Tool Preparation

1. First modify the WiFi name and password in the program according to the actual situation, and then connect the computer to this WiFi. For example, set both the WiFi name and password to "hiwonder".

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image29.png"  />

2. After successful connection, simultaneously press and hold **Win + R** then enter **cmd** to open the Windows terminal. Enter the **ipconfig** command, locate the **IPv4 Address** in **Wireless LAN adapter WLAN**, and select that IP address in the network debugging assistant.

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image31.png"  />

3. In [2. Softwares\2.6 Network Debugging Assistant](https://store.hiwonder.com.cn/tool/Network_Debugging_Assistant/NetAssist.exe), double-click **NetAssist.exe** to open the network debugging assistant tool.

   <img class="common_img" src="../_static/media/chapter_6/section_4/media/image14.png"  />

4. After opening **Network Debug Assistant**, configure as indicated in the figure below, and then modify the corresponding server IP address and port number in the program. After modification, run the program.

<img class="common_img" src="../_static/media/chapter_6/section_5/media/image26.png"  />

### 6.5.4 Program Outcome

After startup, the program connects to the specified WiFi and obtains the IP address. It creates a UDP client socket and sends 10 numbered string messages to the target server IP and port. After all messages are sent, the socket is closed and the program exits.

<img class="common_img" src="../_static/media/chapter_6/section_5/media/image27.png"  />

### 6.5.5 Program Analysis

1. The program imports the required modules including `socket` for UDP communication, `time` for delay control, and `network` for WiFi connection, and defines the function `udpclient()` to encapsulate the client logic.

```python
import socket
import time
import network

def udpclient():
```

2. WiFi and server information configuration includes SSID name, password, server IP address and port number for subsequent network connection and data transmission

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"
    SERVER_IP = "Your_IP_address"
    SERVER_PORT = 8080
```

3. The program initializes the WLAN interface as STA client mode and attempts to connect to the specified WiFi. If the connection is not established, wait in a loop. If the timeout exceeds 15 seconds, report a connection failure.

```python
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timeout! Please check the SSID, password or signal strength.")
                return
            time.sleep(1)
```

4. Network information is printed including IP, subnet mask, gateway and DNS after successful WiFi connection for debugging.

```python
    if wlan.isconnected():
        print("WiFi connected successfully!")
        print("Network information:", wlan.ifconfig())
    else:
        print("WiFi connection failed")
        return
```

5. The program uses `socket.getaddrinfo()` to obtain the server address information for subsequent UDP data transmission. If the acquisition fails, print an error and exit.

```python
    try:
        ai = socket.getaddrinfo(SERVER_IP, SERVER_PORT)
        addr = ai[0][-1]
        print("Target server address:", addr)
    except OSError as e:
        print(f"Failed to acquire address information: {e}")
        return
```

6. The program creates a UDP socket for sending data to the server.

```python
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
```

7. The code sends 10 numbered messages in a loop, using the `sendto()` method to send data to the server address, with an interval of 0.2 seconds between each send, and prints the sent content on the terminal.

```python
    for i in range(10):
        message = "hiwonder K230 UDP {0} \r\n".format(i)
        print(f"Sending -> {message.strip()}")
        s.sendto(message.encode('utf-8'), addr)
        time.sleep(0.2)
```

8. After sending completes, the program delays 1 second to close the socket and prints a client termination prompt.

```python
    time.sleep(1)
    s.close()
    print("Client operation finished")
```

9. The `udpclient()` function is called to start the UDP client.

```python
udpclient()
```

## 6.6 UDP_Server

### 6.6.1 Experiment Overview

This experiment implements the UDP server function of the WonderMK vision module based on MicroPython. After connecting to the local area network via WiFi, it listens for UDP messages on a specific port to achieve bidirectional communication with the client.

### 6.6.2 Program Execution and Download

Locate the **06_UDP-Server.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.6.3 Tool Preparation

1. Modify the WiFi name and password in the program as per actual conditions. Connect the computer to this WiFi. For example, both the WiFi name and password are set to "hiwonder".

<img class="common_img" src="../_static/media/chapter_6/section_6/media/image30.png"  />

2. After successful connection to the computer, press and hold **Win+R**, then enter **cmd** to open the Windows terminal. Enter the command **ipconfig**, locate **IPv4 Address** in **Wireless LAN Adapter WLAN**, and select that IP address in the network debugging assistant.

<img class="common_img" src="../_static/media/chapter_6/section_3/media/image31.png"  />

3. In [2. Softwares\2.6 Network Debugging Assistant](https://store.hiwonder.com.cn/tool/Network_Debugging_Assistant/NetAssist.exe), double-click **NetAssist.exe** to open the network debugging assistant tool.

   <img class="common_img" src="../_static/media/chapter_6/section_4/media/image14.png"  />

4. Open **Network Debug Assistant** and select as marked in the following figure.

<img class="common_img" src="../_static/media/chapter_6/section_6/media/image28.png"  />

### 6.6.4 Program Outcome

After program startup, WonderMK connects to the specified Wi-Fi and obtains an IP address. A UDP server socket is then created to listen for messages from clients. Upon receiving a message, the content is printed and an acknowledgment is sent back. The server automatically closes after receiving up to 10 messages.

<img class="common_img" src="../_static/media/chapter_6/section_6/media/image29.png"  />

### 6.6.5 Program Analysis

1. The program imports the required modules: `socket` for UDP communication, `time` for delay control, and `network` for WiFi connection, and defines the function `udpserver()` to encapsulate the server logic.

```python
import socket
import time
import network

def udpserver():
```

2. WiFi information is configured, including SSID and password, for device network connection.

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"
```

3. The code initializes the WLAN interface as STA client mode and attempts to connect to the specified WiFi. If not connected, wait in a loop. A connection failure is prompted after a 15 second timeout.

```python
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timed out! Check SSID, password or signal strength.")
                return
            time.sleep(1)
```

4. After successful WiFi connection, the device IP is obtained and network information including device IP, subnet mask, gateway and DNS is printed for debugging.

```python
    if wlan.isconnected():
        ip = wlan.ifconfig()[0]
        print("WiFi connected successfully!")
        print("Network information:", wlan.ifconfig())
    else:
        print("WiFi connection failed")
        return
```

5. The program obtains the local address information, creates a UDP socket, sets `SO_REUSEADDR` to allow address reuse, binds to the local IP and port 8080, and uses it to receive messages from clients.

```python
    ai = socket.getaddrinfo(ip, 8080)
    addr = ai[0][-1]

    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(addr)
```

6. The code prints server startup prompt and sets socket receive timeout to 10 seconds to avoid long blocking waits.

```py
    print(f"UDP server started on {ip} Port:8080\n")
    s.settimeout(10.0)
```

7. The program adopts a loop to receive up to 10 client messages. It uses `recvfrom()` to obtain the client address and message content and prints the messages. A confirmation message will be sent to the client upon message reception.

```python
    count = 0
    while count < 10:
        try:
            data, client_addr = s.recvfrom(1024)
            print(f"Message received from {client_addr}: {data.decode('utf-8').strip()}")

            response = f"Received message: {data.decode('utf-8').strip()}".encode('utf-8')
            s.sendto(response, client_addr)
            count += 1
```

8. In exception handling, if a receive timeout occurs, a prompt is printed to continue waiting. For other exceptions, the program prints an error message and exits the loop.

```python
        except OSError:
            print("Timeout while waiting for client message... Keep waiting...")
            continue
        except Exception as e:
            print(f"An error occurred: {e}")
            break
```

9. After the loop ends, the program closes the socket and prints the server shutdown prompt.

```python
    s.close()
    print("UDP server closed.")
```

10. The `udpserver()` function is called to start the UDP server.

```python
udpserver()
```

## 6.7 HTTP\_Client

### 6.7.1 Experiment Overview

This experiment implements the WonderMK vision module to connect to the internet via WiFi using MicroPython and sends HTTP requests to a web server through a TCP Socket to retrieve web page data.

### 6.7.2 Program Execution and Download

Locate the **07_HTTP-Client.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For specific download steps, see [Section 6.1 Program Download](#anther6.1).

### 6.7.3 Program Outcome

After the program runs, it first connects to WiFi and prints the network and MAC address information. Then it resolves the domain name and connects to the remote web server, sending HTTP requests in stream mode and normal send-receive mode respectively, and receives the web page response data. The serial terminal can display the returned HTTP message content. Finally, the socket connection is automatically closed.

<img class="common_img" src="../_static/media/chapter_6/section_7/media/image14.png"  />

### 6.7.4 Program Analysis

1. The program imports the required modules for network communication `network`, `socket`, and `time`, and defines the main function `main(use_stream=True)` to control whether to use stream mode or normal send/receive mode through parameters.

```python
import network
import socket
import time

def main(use_stream=True):
```

2. The program configures WiFi information and initializes WLAN to STA mode. If not connected, it attempts to connect and sets a 15-second timeout mechanism to avoid persistent blocking.

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timeout! Please check the SSID, password or signal strength.")
                return
            time.sleep(1)
```

3. After WiFi connection is successful, the program prints network parameters and attempts to read and display the device MAC address for network debugging and device identification.

```python
    if wlan.isconnected():
        print("WiFi connected successfully!")
        print("Network information:", wlan.ifconfig())
        try:
             mac_addr = wlan.config("mac")
             print("MAC address:", mac_addr)
        except Exception as e:
             print(f"Failed to obtain MAC address: {e}")
    else:
        print("WiFi connection failed. Program exits.")
        return
```

4. The program creates a TCP socket and retries up to 3 times in a loop to resolve the domain name using `getaddrinfo()` `www.baidu.com` to improve success rate under unstable network conditions.

```python
    s = socket.socket()
    ai = []

    for attempt in range(3):
        try:
            ai = socket.getaddrinfo("www.baidu.com", 80)
            break
        except OSError as e:
            print(f"Attempt {attempt + 1} Failed to get address info: {e}, retrying...")
            time.sleep(1)

    if not ai:
        print("Failed to obtain target address. Cannot proceed.")
        s.close()
        return
```

5. After parsing the server address, the program prints the address information and attempts to establish a TCP connection. If the connection fails, close the socket and exit.

```python
    addr = ai[0][-1]
    print("Target address info:", ai)
    print("Resolved connection address:", addr)

    try:
        s.connect(addr)
    except OSError as e:
        print(f"Failed to connect to target address: {e}")
        s.close()
        return
```

6. Different data interaction modes are selected according to the input parameter, and a prompt indicating the current request mode is printed.

```python
    print("\n--- Start HTTP Request (Mode: {}) ---".format("Stream" if use_stream else "Send/Recv"))
```

7. When using stream mode, the code encapsulates the Socket as a file-like object through `makefile()` to send an HTTP request and reads the complete response content in a manner similar to file read and write operations.

```python
    if use_stream:
        s_file = s.makefile("rwb", 0)
        s_file.write(b"GET /index.html HTTP/1.0\r\n\r\n")
        print(s_file.read())
        s_file.close()
```

8. When using normal send/receive mode, the program sends HTTP requests directly by `send()` and receives the data returned by the server through `recv()`.

```python
    else:
        s.send(b"GET /index.html HTTP/1.0\r\n\r\n")
        print(s.recv(4096))
```

9. The code closes the socket after the request is complete and prints a message indicating the end of communication.

```
	s.close()
    print("--- Request finished, Socket closed ---\n")
```

10. The main program calls `main()` twice to demonstrate the network communication effect of stream mode and normal send/receive mode.

```python
print("Running in Stream mode...")
main(use_stream=True)

print("Running in Send/Recv mode...")
main(use_stream=False)
```

## 6.8 HTTP_Server

### 6.8.1 Experiment Overview

This experiment is based on the K230 CanMV and MicroPython platforms to implement a simple TCP HTTP server. After connecting to the local area network via WiFi, the device listens for HTTP requests sent by browsers or clients on a designated port and returns customized web page content.

### 6.8.2 Program Execution and Download

Locate the **08_HTTP-Server.py** file in the [Source Code](https://drive.google.com/drive/folders/1O5ppC-meeKm2lpQFWURLuKvdqyPl9pqa?usp=sharing) folder in the same directory as this document. For detailed download steps, refer to [6.1 Program Download](#anther6.1).

### 6.8.3 Program Outcome

1. After the program runs, the terminal prints IP address information. Copy the URL indicated in the following figure.

<img class="common_img" src="../_static/media/chapter_6/section_8/media/image11.png"  />

2. Open the browser, enter the copied URL, and press **Enter**.

<img class="common_img" src="../_static/media/chapter_6/section_8/media/image12.png"  />

3. After entering the URL, the browser sends an HTTP request to the WonderMK vision module. WonderMK returns a response after receiving the request. The page then displays the returned message.

<img class="common_img" src="../_static/media/chapter_6/section_8/media/image16.png"  />

### 6.8.4 Program Analysis

1. The program imports the required modules for network communication and defines the `tcp_http_server()` function, which is used to build and run a TCP HTTP server.

```python
import socket
import time
import network

def tcp_http_server():
```

2. The code configures the WiFi SSID and password and initializes the wireless network adapter in STA mode. If not yet connected, it initiates the connection and sets a 15-second timeout.

```python
    WIFI_SSID = "your_ssid_name"
    WIFI_PASSWORD = "your_ssid_password"

    # Start WiFi
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print(f"Connecting to WiFi network: {WIFI_SSID}...")
        wlan.connect(WIFI_SSID, WIFI_PASSWORD)
        start_time = time.time()
        while not wlan.isconnected():
            if time.time() - start_time > 15:
                print("WiFi connection timeout! Please check the SSID, password, or signal strength.")
                return
            time.sleep(1)
```

3. Upon successful WiFi connection, the program obtains the local IP address and prints the network configuration information. This IP address is used as the server address for subsequent browser access.

```python
    if wlan.isconnected():
        ip = wlan.ifconfig()[0]
        print("WiFi connected successfully!")
        print("Network information:", wlan.ifconfig())
    else:
        print("WiFi connection failed.")
        return
```

4. The program defines HTTP response template, counter, and socket variable to prepare for subsequent server creation and connection handling.

```python
    CONTENT_TEMPLATE = b"""HTTP/1.0 200 OK

Hello Hiwonder k230 canmv! Request number: %d
"""
    counter = 0
    s = None
    client_sock = None
```

5. A TCP socket is created and bound to local port `8081`. Afterwards, the socket enters the listening state to signify that the server is prepared to receive client connections.

```python
    try:
        addr = ('0.0.0.0', 8081)
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        try:
            s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        except Exception:
            pass
        s.bind(addr)
        s.listen(5)
        s.setblocking(True)
        print(f"TCP HTTP server started. Access URL: http://{ip}:8081")
```

6. In the main loop, the code calls `accept()` to wait for a client connection. After the request arrives, it prints the client address and sets the receive timeout.

```python
        while True:
            try:
                client_sock, client_addr = s.accept()
                print(f"Client connection from: {client_addr}")

                try:
                    client_sock.settimeout(5)
                except Exception:
                    pass
```

7. In the main loop, the program invokes `accept()` to wait for incoming client connections. Once a connection request arrives, it prints the client address and configures the receive timeout for the connection socket.

```python
                request = b""
                while True:
                    try:
                        chunk = client_sock.recv(1024)
                        if not chunk:
                            break
                        request += chunk
                        if b"\r\n\r\n" in request:
                            break
                    except OSError as e:
                        err_no = e.args[0] if len(e.args) > 0 else None
                        if err_no == 11:
                            time.sleep(0.1)
                            continue
                        else:
                            print("recv error:", e)
                            break
                    except Exception as e:
                        print("recv exception:", e)
                        break
```

8. The program prints the received HTTP request content and generates HTTP response data based on the counter to send to the client browser.

```python
                print("Request received:")
                try:
                    print(request.decode('utf-8', 'replace'))
                except Exception:
                    print(request)

                response = CONTENT_TEMPLATE % counter
                try:
                    client_sock.send(response)
                except Exception as e:
                    print("Error sending response:", e)

                counter += 1
```

9. The code closes the client socket after each request to prevent resource leaks.

```python
            finally:
                if client_sock:
                    try:
                        client_sock.close()
                    except Exception:
                        pass
                    client_sock = None
```

10. The server delays for 1 second after processing each request and determines whether to exit the main loop based on the counting condition.

            time.sleep(1)
            
            # If only one request is to be processed, exit.
            if counter > 0:
                print("Server response completed. Exiting.")
                break

11. The server socket is closed within the `finally` block to guarantee the release of network resources upon program termination.

```python
    finally:
        if s:
            try:
                s.close()
            except Exception:
                pass
        print("TCP HTTP server closed.")
```

12. The program carries out main entry detection. The HTTP server is started when the script is executed as the main program.

```python
if __name__ == '__main__':
    tcp_http_server()
```