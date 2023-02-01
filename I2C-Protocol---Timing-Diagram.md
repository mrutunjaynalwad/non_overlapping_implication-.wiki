## I2C Data Transmission Architecture

![Introduction-to-I2C-Message-Frame-and-Bit-2](https://user-images.githubusercontent.com/110443214/215275150-33203799-040f-40d7-96e5-3c1b40b220d3.png)

                                          Figure.1. Data Frame


* **Start Condition**: The SDA line switches from a high voltage level to a low voltage level before the SCL line switches from high to low.

* **Stop Condition**: The SDA line switches from a low voltage level to a high voltage level after the SCL line switches from low to high.  

* **Address Frame**: A 7 or 10 bit sequence unique to each slave that identifies the slave when the master wants to talk to it.

* **Read/Write Bit**: A single bit specifying whether the master is sending data to the slave (low voltage level) or requesting data from it (high voltage level).

* **ACK/NACK Bit**: Each frame in a message is followed by an acknowledge/no-acknowledge bit. If an address frame or data frame was successfully received, an ACK bit is returned to the sender from the receiving device.

* **ADDRESSING**:I2C doesn’t have slave select lines like SPI, so it needs another way to let the slave know that data is being sent to it, and not another slave. It does this by addressing. The address frame is always the first frame after the start bit in a new message.The master sends the address of the slave it wants to communicate with to every slave connected to it. Each slave then compares the address sent from the master to its own address. If the address matches, it sends a low voltage ACK bit back to the master. If the address doesn’t match, the slave does nothing and the SDA line remains high.

* **READ/WRITE BIT**:The address frame includes a single bit at the end that informs the slave whether the master wants to write data to it or receive data from it. If the master wants to send data to the slave, the read/write bit is a low voltage level. If the master is requesting data from the slave, the bit is a high voltage level.

* **THE DATA FRAME**:After the master detects the ACK bit from the slave, the first data frame is ready to be sent.
The data frame is always 8 bits long, and sent with the most significant bit first. Each data frame is immediately followed by an ACK/NACK bit to verify that the frame has been received successfully. The ACK bit must be received by either the master or the slave (depending on who is sending the data) before the next data frame can be sent. After all of the data frames have been sent, the master can send a stop condition to the slave to halt the transmission. The stop condition is a voltage transition from low to high on the SDA line after a low to high transition on the SCL line, with the SCL line remaining high.







The I2C protocol is broken up into frames. Communication starts from the controller device with an address frame. The address frame is followed by one or more data frames consisting of one byte. Each frame also has an acknowledge bit to ensure that the target device or controller device has received communication.

## Start Bit

* At the beginning of the address frame, the controller device initiates a START condition. First, the controller device pulls SDA low, and then it pulls SCL low for the START. This allows the controller device to claim the bus without contention from other controller devices on the bus.  

![Start_condition](https://user-images.githubusercontent.com/113416660/215014099-0cadcbfc-726c-4bc0-83bb-940de5be2d77.png)  

## Address Frame  

* Each I2C target device has an associated I2C address. When the controller device wants to communicate with a particular device it uses its device address to send or receive data in the following I2C frames. The I2C address consists of 7 bits and devices on the I2C should have a unique address on the bus.  
* A 7-bit address would normally imply 2^7 (or 128) unique addresses. However, there are several reserved I2C addresses that limit the number of possible devices. The address is sent with the SDA as the data and SCL as the serial clock. With this information, you should be able to read through the I2C communication of a device and understand what is being sent back and forth from the controller device and the target device.

![Address_Farme](https://user-images.githubusercontent.com/113416660/215015190-240beecb-373b-4a8d-ac09-bb2f57e2dc4a.png)  

## Read/Write Bit

* Following the address is the read–write bit. If this bit is 1, then the controller is asking the target device to read data from it. If this bit is 0, then the controller is asking to write data to the target device.  

![Read_Write_bit](https://user-images.githubusercontent.com/113416660/215015535-094e69f6-203c-4719-815b-3bdc13f70849.png)  

## Acknowledge Bit For Address Frames 

* After any byte of communication between the controller device and the target device, one more bit is used to verify the communication was successful. At the end of the address byte communication, the target device pulls down the SDA during the SCL pulse to indicate that it understood that it was being contacted by the controller. This is known as an ACKT or acknowledge bit for the target. If this bit is high, then no target device understood that it was being contacted and the communication was unsuccessful. If the bit is high, this is known as a NACK and there was no acknowledge bit.  
* When SDA remains HIGH during this ninth clock pulse, this is defined as the Not Acknowledge signal. The controller can then generate either a STOP condition to abort the transfer, or a repeated START condition to start a new transfer. There are five conditions that lead to the generation of a NACK:
1. No receiver is present on the bus with the transmitted address so there is no device to respond with an acknowledge.  
2. The receiver is unable to receive or transmit because it is performing some real-time function and is not ready to start communication with the controller.
3. During the transfer, the receiver gets data or commands that it does not understand.
4. During the transfer, the receiver cannot receive any more data bytes.
5. A controller-receiver must signal the end of the transfer to the target transmitter.

![Acknowledge_Bit](https://user-images.githubusercontent.com/113416660/215015900-492d377b-9d27-43e2-85b3-eb931931ceaa.png)  

## Data Frame  

* The address frame is followed by one or more data frames. These frames are sent one byte at a time.  

![Data_Frame](https://user-images.githubusercontent.com/113416660/215016327-5e3d50b4-403a-4293-bcd8-2a92a3d11266.png)  

## Acknowledge For Data Frames

* After the data byte is transferred, there is another ACKT, or acknowledge from the target. If the data byte is a write to the device, then the target device pulls the SDA low to ACKnowledge the transfer.
* If the data byte is a read from the device, the controller pulls the SDA low for an ACKC, or acknowledge from the controller, to acknowledge the receipt of the data.   
 

![Ack_for_data_farmes](https://user-images.githubusercontent.com/113416660/215016773-1b13d07e-a7dc-4237-8402-fdb6d43eeb31.png)  

## Stop Bit

* After the communication is completed, the controller issues an I2C STOP condition. SCL is first released and then SDA is released. This is the controller indicating that the communication is completed and the I2C bus is released.  

![Stop_Bit](https://user-images.githubusercontent.com/113416660/215017252-247e1328-5b6b-4e93-ad3d-2a0cb5df992b.png)  

This is the basic setup for any I2C communication between the controller device and the target device. Communication may be comprised of more than one byte of data, and it may take a write and a read from the device to read any given device register.


## Advantages of using I2C

* Has a low pin/signal count even with numerous devices on the bus.

* Flexible, as it supports multi-master and multi slave communication.

* Simple as it only uses 2 bidirectional wires to establish communication among multiple devices.

* Adaptable as it can adapt to the needs of various slave devices.

## Advantages of using I2C over SPI

* I2C is half duplex communication and SPI is full duplex communication.

* I2C supports multi master and multi slave and SPI supports single master.

* I2C is a two wire protocol and SPI is a four wire protocol.

* I2C supports clock stretching and SPI does not have clock stretching.

## Disadvantages of using I2C

* Slower speed as it requires pull-up resistors rather than push-pull resistors used by SPI.  It also has an open-drain design = limited speed.

* Requires more space as the resistors consume valuable PCB real estate.

* May become complex as the number of devices increases.






