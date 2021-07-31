sdr-modem latency depends on the ```buffer_size``` parameter. The bigger buffer the smaller CPU consumption and bigger latency. The smaller buffer the bigger CPU consumption and smaller latency.

sdr-modem supports several SDR types:
* sdr-server 
* plutosdr

sdr-server has its own buffers, which should increase overall latency. Below is the latency measurements for different ```buffer_size``` values and SDR types.

## Testing environment

The general idea of the test is to send payload via TX, receive from RX and measure the time difference. The payload length is 256 byte transferred within the single HDLC frame.

### sdr-server

For sdr-server test Pluto's TX port was connected to RTL-SDR RX port.

### plutosdr

For plutosmr-based tests Pluto's TX port was connected to Pluto's RX port.

### 131072 buffer

### 16384 buffer

### 8192 buffer
