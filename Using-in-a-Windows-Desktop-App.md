```
	var port = new System.IO.Ports.SerialPort("COM3", 9600); //change parameters to match your serial port
	var device = new NmeaParser.SerialPortDevice(port);
	device.MessageReceived += device_NmeaMessageReceived;
        device.StartAsync();
...
private void device_NmeaMessageReceived(NmeaParser.NmeaDevice sender, NmeaParser.Nmea.NmeaMessage args)
{
   // called when a message is received
}								
```