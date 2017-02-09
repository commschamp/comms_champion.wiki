# PLUGINS
The [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) are there to provide consistent environment for binary protocols visualisation, traffic monitor and analysis. They are all plugin based. Plugins are used to select I/O socket, protocol definition itself as well as zero or more data filters in between.

![image: plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins.png)

The "socket" and "protocol" plugins are "must have" ones, without them the tools won't be able to operate properly. The "filters", on the other hand, are optional. They need to be used when there are any additional transport layers between
the raw data received by the I/O socket and the data delivered to the analysed communication protocol for processing. Good example would be analysing custom protocol, when messages are delivered using [MQTT-SN](http://mqtt.org/2013/12/mqtt-for-sensor-networks-mqtt-sn) transport protocol over **UDP/IP** socket. The plugins configuration would look like this:

![image: mqttsn plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/mqttsn.png)

The filters may modify the incoming data prior to reporting the result to the following filter or protocol itself, or drop the data altogether when its irrelevant to the other filters or protocol itself. The filters are also allowed to generate data regardless of any protocol activity.

The "mqttsn filter" plugin from the example above is responsible to manage the whole underlying **MQTT-SN** protocol communication while forwarding only received "protocol" relevant data. When the "protocol" plugin generates data to be sent, the "mqttsn filter" wraps it in its internal **PUBLISH** message and forwards the result to the socket to be delivered over the I/O link.

# CC_VIEW
The main application of the provided [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) is called cc_view. It is a GUI application, which allows visual analysis of the exchanged messages. When the application is started, the only available button is in the top left corner. It must be used to select plugins to load:

![image: select plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/select_plugins.png)

When clicked the plugin selection dialog pops up. The left side contains available plugins. They are split by their types: "sockets" are at the top, "protocols" are at the bottom and "filters" are in the middle. Selection of the plugin is performed via double-click on it.

![image: available plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins_available.png)

When plugin is selected it appears at the top right area.

![image: selected plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins_selected.png)

Once selected, it becomes possible to configure the plugin if needed. 

![image: selected plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins_config.png)

The save/load of the plugins with their configuration is also available.

![image: selected plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins_save_load.png)

When both necessary "socket" and "protocol" are selected, the "Apply" button at the bottom right becomes available. When clicked the selected plugins will be applied and rest of the buttons become available.

![image: selected plugins](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/plugins_applied.png)

Depending on the socket type, the connection to the server / device may be required. It is performed by clicking to the <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/connect.png" width=20> button at the top left corner.

The top left area is used to display all the messages that have been sent or received. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/start.png" width=20> button allows reception of the incoming messages. The "toggle" buttons to the right (<img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/error_log.png" width=20><img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/msg_recv.png" width=20><img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/msg_send.png" width=20>) allow control of what kind of messages to display. They allow to enable / disable display of received and sent messages as well as display of detected garbage input.

![image: messages all](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/messages_all.png)

The bottom left area is used to create and send messages of the protocol. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add.png" width=20> button can be used to create and configure new single message. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add_raw.png" width=20> button can be used to create new message(s) out of raw data dump.

![image: messages all](https://dl.dropboxusercontent.com/u/46999418/comms_champion/wiki/messages_send.png)

When <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add.png" width=20> is clicked, new dialog pops up where the selected protocol message can be chosen and values configured.