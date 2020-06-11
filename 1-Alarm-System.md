The alarm system is split into **alarms** and the **server**.

Alarms are Arduino-based components, either sensor nodes or control panels, that can be placed around the home. A server (denoted Neighborhood Watch Server in the graphic below) is a central device in a neighborhood that monitors alarms and sends out text messages when necessary. Alarms communicate by sending LoRa-signals, that are picked up by the server through **The Things Network** using a **TTN Gateway**.

[[Images/alarmsystem_basics.png|Overview of alarm system]]
>Overview of alarm system. Image credit: [baaabuuu](https://github.com/baaabuuu)


The respective source code for alarms and the server can be found in the two subfolders inside *alarm-system*.

