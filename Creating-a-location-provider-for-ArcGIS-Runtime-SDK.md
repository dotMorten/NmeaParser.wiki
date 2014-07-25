Below is an implementation for use with the [ArcGIS Runtime SDK for .NET](http://developers.arcgis.com/net). Use this location provider on the MapView's LocationDisplay to send it location data from your NMEA device to display your current location on a map.

Usage:
```
NmeaParser.NmeaDevice device = new NmeaParser.NmeaFileDevice("NmeaSampleData.txt");
mapView.LocationDisplay.LocationProvider = new NmeaLocationProvider(device);
mapView.LocationDisplay.IsEnabled = true;
```

**NmeaLocationProvider.cs**
```
using Esri.ArcGISRuntime.Geometry;
using System;

namespace SampleApp.WinDesktop
{
	public class NmeaLocationProvider : Esri.ArcGISRuntime.Location.ILocationProvider
	{
		public event EventHandler<Esri.ArcGISRuntime.Location.LocationInfo> LocationChanged;
		private NmeaParser.NmeaDevice device;

		public NmeaLocationProvider(NmeaParser.NmeaDevice device)
		{
			this.device = device;
			device.MessageReceived += device_MessageReceived;
		}

		private void device_MessageReceived(NmeaParser.NmeaDevice sender, NmeaParser.Nmea.NmeaMessage args)
		{
			if (args is NmeaParser.Nmea.Gps.Gprmc)
			{
				var rmc = (NmeaParser.Nmea.Gps.Gprmc)args;
				if(rmc.Active && LocationChanged != null)
				{
					LocationChanged(this, new Esri.ArcGISRuntime.Location.LocationInfo()
					{
						Course = rmc.Course,
						Speed = rmc.Speed,
						Location = new Esri.ArcGISRuntime.Geometry.MapPoint(rmc.Longitude, rmc.Latitude, SpatialReferences.Wgs84)
					});
				}
			}
		}

		public System.Threading.Tasks.Task StartAsync()
		{
			return this.device.OpenAsync();
		}

		public System.Threading.Tasks.Task StopAsync()
		{
			return this.device.CloseAsync();
		}
	}
}

```

