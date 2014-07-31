Ensure the "ID_CAP_PROXIMITY" capability is enabled in the WMAppManifest.xml file.

Make sure your Bluetooth device is paired with the phone.

```csharp
// Search for all paired devices
PeerFinder.AlternateIdentities["Bluetooth:Paired"] = "";
//Get all devices
var devices = await PeerFinder.FindAllPeersAsync();
//Select device by name (in this case TruePulse 360B Laser Range Finder)
var TruePulse360B = devices.Where(t => t.DisplayName.StartsWith("TP360B-")).FirstOrDefault();
if (TruePulse360B != null)
{
	var device = new NmeaParser.BluetoothDevice((PeerInformation)TruePulse360B);
	device.MessageReceived += device_NmeaMessageReceived;
}
device.StartAsync();
...
private void device_NmeaMessageReceived(NmeaParser.NmeaDevice sender, NmeaParser.Nmea.NmeaMessage args)
{
   // called when a message is received
}								
```