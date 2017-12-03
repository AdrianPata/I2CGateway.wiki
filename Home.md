**Description**

The scope of the project is to allow the connection of multiple UART devices to a single device. Usually a device has one or two UART ports and it is a difficult to connect a third one. 

I thought about adding some small PIC12F1840 devices wihich act as gateways to an I2C bus. This gateways have an UART port to which a device can connect, and an I2C port connected to a bus. The master device is using the I2C bus to address the gateways and the devices behind.

[[img/I2C_Bus.jpg]]

[[img/I2C_Bus_Detail.jpg]]

[[img/I2CGateway_Pinout.jpg]]

