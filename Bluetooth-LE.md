Bluetooth tasks are performed in the background using a scheduled job. The one exception is scanning for Bluetooth devices which is initiated by the user. This is performed as an asynchronous task to prevent lagging the UI thread.

Features include:

* scanning for nearby RIOT devices
* pairing with a user-selected RIOT device
* periodically receiving data from devices

# Resources

[Bluetooth Low Energy Android Documentation](https://developer.android.com/guide/topics/connectivity/bluetooth-le.html)