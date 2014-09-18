Phone Info is an example application for retrieving both static and dynamic
properties of a Windows Phone device.

![Fixed features view on Nokia Lumia 930 (Windows Phone 8.1 version)](https://raw.github.com/nokia-developer/phone-info/master/doc/screenshots_wp8_1/pi_fixed_small.png)&nbsp;
![Dynamic features view on Nokia Lumia 930 (Windows Phone 8.1 version)](https://raw.github.com/nokia-developer/phone-info/master/doc/screenshots_wp8_1/pi_dynamic_small.png)&nbsp;
![Camera features view Nokia Lumia 930 (Windows Phone 8.1 version)](https://raw.github.com/nokia-developer/phone-info/master/doc/screenshots_wp8_1/pi_camera_1_small.png)&nbsp;
![Sensor features view on Nokia Lumia 930 (Windows Phone 8.1 version)](https://raw.github.com/nokia-developer/phone-info/master/doc/screenshots_wp8_1/pi_sensors_2_small.png)

*Screenshots from Windows Phone 8.1 version running on Nokia Lumia 930.*

## Implementation ##

`DeviceProperties` is the class, which resolves all the device features (see the
list of features below). In version 2.0 the class is compatible with universal
apps although the UI of Phone Info app is implemented only for Windows Phone.
In other words, you can include the class in your own Windows 8.1 application.
`DeviceProperties` class in Phone Info 2.0 is dependent on SensorCore API
package, which can be installed via Nuget package manager.

## Features ##

| **Feature** | **Version 2.0 (WP 8.1)** | **Version 1.2 (WP 8)** |
| ----------- | ------------------------ | ---------------------- |
| **General information about the phone** | | |
| Device name | X | |
| Manufacturer | X | X |
| Hardware version | X | X |
| Firmware version | X | X |
| Operator | | X |
| **Battery and power** | | |
| Battery status information availability | X | X |
| Power source (is connected to charger) | | X |
| Remaining battery charge | X | |
| Power saving mode enabled | X | |
| **Camera** | | |
| Back camera availability | X | X |
| Front camera availability | X | X |
| Back camera flash availability | X | X |
| Front camera flash availability | X | X |
| Back camera auto focus availability | X | |
| Back camera photo resolutions | X | |
| Front camera photo resolutions | X | |
| Back camera video resolutions | X | |
| Front camera video resolutions | X | |
| **Memory** | | |
| App (current) memory usage | X | X |
| App memory usage limit | X | X |
| App memory peak | | X |
| Device total memory | | X |
| **Screen and display** | | |
| Screen resolution | X | X |
| Raw DPI for width and height | (Possible, but dropped from interface) | X |
| Display size | X | |
| **Sensor availability** | | |
| Accelerometer | X | X |
| Compass | X | X |
| Gyro | X | X |
| Inclinometer | X | X |
| Motion API | | X |
| Orientation | X | X |
| Proximity (NFC) | X | X |
| SensorCode: Activity monitor API | X | |
| SensorCode: Place monitor API | X | |
| SensorCode: Step counter API | X | |
| SensorCode: Track point monitor API | X | |
| **Other harware properties** | | |
| Processor core count | X | |
| SD card present | X | X |
| Vibra availability | X | X |
| FM radio availability | | X |
| **Theme** | | |
| Theme (dark/light) | X | X |
| Theme accent color | X | X |

## Including `DeviceProperties` class to your own project ##

Note: These instructions apply for Phone Info version 2.0 only.

`DeviceProperties` class can be easily taken into use in any Windows (Phone) 8.1
project. The only thing you have to change is the namespace of the class to
match your own project. Since Phone Info 2.0 resolves also SensorCore API
availability, `DeviceProperties` class is dependent on SensorCore API, which can
be installed via Nuget package manager. If you don't utilise SensorCore APIs in
your project, you can comment out SensorCore specific code to avoid the need of
installing the packages.

To resolve the device properties you must first acquire the `DeviceProperties`
instance (the class is a singleton). Since some of the device properties need to
be resolved asynchronously, `IsReadyChanged` event is implemented to provide
information, when the resolving of the properties is complete.

In `App` class or e.g. on your main page add the following:

```cs
DeviceProperties deviceProperties = DeviceProperties.GetInstance();
deviceProperties.IsReadyChanged += OnPropertiesResolvedChanged;
deviceProperties.ResolveAsync(); // Starts resolving the device properties
```

Implement the event handler so that you know, when you can safely use the values
provided by `DeviceProperties`:

```cs
private void OnPropertiesResolvedChanged(object sender, bool e)
{
    if (e)
    {
        // Properties have been resolved
        // Do whatever you want with them here

        // Example: Dump back camera photo resolutions to debug output
        foreach (var resolution in DeviceProperties.GetInstance().BackCameraPhotoResolutions)
        {
            System.Diagnostics.Debug.WriteLine(resolution);
        }
    }
}
```

## Downloads ##

| **Version** | **Compatibility** | **Source code (zip)** | **Source code (tar.gz)** | **Binary** |
| ----------- | ----------------- | --------------------- | ------------------------ | ---------- |
| **Phone Info 2.0** | Compatibility: Windows (Phone) 8.1 | [Source code (zip)](https://github.com/nokia-developer/phone-info/archive/v2.0.zip) | [Source code (tar.gz)](https://github.com/nokia-developer/phone-info/archive/v2.0.tar.gz) | [Windows Phone 8.1 binary (appxbundle)](https://github.com/nokia-developer/phone-info/releases/download/v2.0/PhoneInfo_2.0.0.0_arm.appxbundle) |
| **Phone Info 1.2** | Compatibility: Windows Phone 8.0 | [Source code (zip)](https://github.com/nokia-developer/phone-info/archive/v1.2.zip) | [Source code (tar.gz)](https://github.com/nokia-developer/phone-info/archive/v1.2.tar.gz) | [Windows Phone 8.0 binary (xap)](https://github.com/nokia-developer/phone-info/releases/download/v1.2/PhoneInfo_Release_AnyCPU.xap) |