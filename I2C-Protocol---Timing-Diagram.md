The I2C protocol is broken up into frames. Communication starts from the controller device with an address frame. The address frame is followed by one or more data frames consisting of one byte. Each frame also has an acknowledge bit to ensure that the target device or controller device has received communication.

## Start Condition:-

At the beginning of the address frame, the controller device initiates a START condition. First, the controller device pulls SDA low, and then it pulls SCL low for the START. This allows the controller device to claim the bus without contention from other controller devices on the bus.  

![Start_condition](https://user-images.githubusercontent.com/113416660/215014099-0cadcbfc-726c-4bc0-83bb-940de5be2d77.png)  
 ```                        I2C-Start Condition      ```
