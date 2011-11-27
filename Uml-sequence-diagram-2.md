Welcome to AndRemote Persistence!<br/>
[Back To Home Page](https://github.com/Saloshp/AndRemote/wiki)<br />
[Back To SDS Page](https://github.com/Saloshp/AndRemote/wiki/Phase-4-%3A-andremote-sds)<br />
[Back To Diagrams Page](https://github.com/Saloshp/AndRemote/wiki/Uml-diagrams)<br />

##AndRemote Sqeuence Diagram (#2) UML Diagram:
**Description:**<br />
Remote user updates his AndRemote application , receiving new data about new controllers information , from the distant server.
<br /><br />
**Flow:**

* Remote user enters his user name and password for accessing the server (for update purposes).
* Security Class of the application communicates with the server trying to confirm login.
* Access Granted, if everything is OK.
* Update is allowed (Accessing  server for loading new data about new controllers info).
* Access authorization is checked again.
* Loading relevant data, if everything is OK.
* Sending data to user.
<br /><br />

![Sqeuence Diagram Number 2 Version 2](https://github.com/downloads/Saloshp/AndRemote/Sequence_Diagram2_ver2.jpg)