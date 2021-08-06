sdr-modem latency depends on the ```buffer_size``` parameter. The bigger buffer the smaller CPU consumption and bigger latency. The smaller buffer the bigger CPU consumption and smaller latency.

sdr-modem supports several SDR types:
* sdr-server 
* plutosdr

sdr-server has its own buffers, which should increase overall latency. Below is the latency measurements for different ```buffer_size``` values and SDR types.

## Testing environment

The general idea of the test is to send payload via TX, receive from RX and measure the time difference. The payload length is 256 byte transferred using the single HDLC frame. Overall 325 bytes:
* 50 bytes training sequence (0b01010101)
* 265 bytes payload (original 256 bytes bit stuffed)
* 10 bytes no signal (0b00000000)

Modulation: 2FSK 9600 baud. Theoretical speed is 325 * 8 / 9600 = ~270ms.

### sdr-server

For sdr-server test Pluto's TX port was connected to RTL-SDR RX port.

![IMG_1375](https://user-images.githubusercontent.com/1614424/127741037-10060152-b928-4b41-814c-2ee1cb31d328.jpg)

### plutosdr

For plutosdr-based tests Pluto's TX port was connected to Pluto's RX port.

![IMG_1374](https://user-images.githubusercontent.com/1614424/127741043-ad35eb9d-4818-4ce4-82e2-5fc250b0f00a.jpg)

### 131072 buffer

![image](https://user-images.githubusercontent.com/1614424/127740852-d5cf3482-9e19-46bd-9949-00a35cd52283.png)

### 16384 buffer

![image](https://user-images.githubusercontent.com/1614424/127740898-9dd4fb8a-99c9-4e7d-aefd-c3a839de46e2.png)

### 8192 buffer

![image](https://user-images.githubusercontent.com/1614424/127740945-aeaf8c75-ce00-445d-8e7e-d3261970331b.png)
