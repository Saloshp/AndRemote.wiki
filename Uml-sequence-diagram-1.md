Welcome to AndRemote Persistence!<br/>
[Back To Home Page](https://github.com/Saloshp/AndRemote/wiki)<br />
[Back To SDS Page](https://github.com/Saloshp/AndRemote/wiki/Phase-4-%3A-andremote-sds)<br />
[Back To Diagrams Page](https://github.com/Saloshp/AndRemote/wiki/Uml-diagrams)<br />

##AndRemote Sqeuence Diagram (#1) UML Diagram:
**Description:**<br />
Remote user updates his AndRemote application , receiving new data about new controllers information , from the distant server.
<br /><br />
**Flow:**

* User enters password  for accessing the "device remote control" of the application.
* AndRemote Security Class checks the user password.
* Device Profile is launched, if everything is OK.
* SignalTiming Object is created, asking the Android API for the current time.
* Procedure sleeps until the next scheduled signal.
* If it is time to execute and  dispatch the signal, the DeviceHandler will be executed.
* The DeviceHandler of the specific device will send a signal to the electrical home device.
* If Procedure was successfully transmitted, the SignalTiming will wait to the next scheduled signal and an OK message will be shown to the user.

![Sqeuence Diagram Number 1 Version 2](https://github.com/downloads/Saloshp/AndRemote/Sequence_Diagram1_ver2.jpg)