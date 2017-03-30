# PLUGINS
The [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) are there to provide consistent environment for binary protocols visualisation, traffic monitor and analysis. They are all plugin based. Plugins are used to select I/O socket, protocol definition itself as well as zero or more data filters in between.

![image: plugins](https://github.com/arobenko/archive/raw/master/comms_champion/wiki/plugins.png)

The "socket" and "protocol" plugins are "must have" ones, without them the tools won't be able to operate properly. The "filters", on the other hand, are optional. They need to be used when there are any additional transport layers between
the raw data received by the I/O socket and the data delivered to the analysed communication protocol for processing. Good example would be analysing custom protocol, when messages are delivered using [MQTT-SN](http://mqtt.org/2013/12/mqtt-for-sensor-networks-mqtt-sn) transport protocol over **UDP/IP** socket. The plugins configuration would look like this:

![image: mqttsn plugins](https://www.dropbox.com/s/t6mxmq6lpfk6hns/mqttsn.png?dl=0)

The filters may modify the incoming data prior to reporting the result to the following filter or protocol itself, or drop the data altogether when its irrelevant to the other filters or protocol itself. The filters are also allowed to generate data regardless of any protocol activity.

The "mqttsn filter" plugin from the example above is responsible to manage the whole underlying **MQTT-SN** protocol communication while forwarding only received "protocol" relevant data. When the "protocol" plugin generates data to be sent, the "mqttsn filter" wraps it in its internal **PUBLISH** message and forwards the result to the socket to be delivered over the I/O link.

# CC_VIEW
The main application of the provided [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) is called **cc_view**. It is a GUI application, which allows visual analysis of the exchanged messages. When the application is started, the only available button is in the top left corner. It must be used to select plugins to load:

![image: select plugins](https://www.dropbox.com/s/zdhbm3w1gkycp36/select_plugins.png?dl=0)

When clicked the plugin selection dialog pops up. The left side contains available plugins. They are split by their types: "sockets" are at the top, "protocols" are at the bottom and "filters" are in the middle. Selection of the plugin is performed via double-click on it.

![image: available plugins](https://www.dropbox.com/s/60k58byqtoku0d8/plugins_available.png?dl=0)

When plugin is selected it appears at the top right area.

![image: selected plugins](https://www.dropbox.com/s/wrxyg9rveq15oqw/plugins_selected.png?dl=0)

Once selected, it becomes possible to configure the plugin if needed. 

![image: selected plugins](https://www.dropbox.com/s/2oy5uw9l6ynzvy9/plugins_config.png?dl=0)

The save/load of the plugins with their configuration is also available. It is recommended to save the new configurations into **config** subfolder of the **CommsChampion** installation path.

![image: selected plugins](https://www.dropbox.com/s/fbfpq20gb0j065y/plugins_save_load.png?dl=0)

When both necessary "socket" and "protocol" are selected, the "Apply" button at the bottom right becomes available. When clicked the selected plugins will be applied and rest of the buttons become available.

![image: selected plugins](https://www.dropbox.com/s/azr1afg2e4bgjr5/plugins_applied.png?dl=0)

Depending on the socket type, the connection to the server / device may be required. It is performed by clicking to the <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/connect.png" width=20> button at the top left corner.

The top left area is used to display all the messages that have been sent or received. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/start.png" width=20> button allows reception of the incoming messages. The "toggle" buttons to the right (<img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/error_log.png" width=20><img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/msg_recv.png" width=20><img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/msg_send.png" width=20>) allow control of what kind of messages to display. They allow to enable / disable display of received and sent messages as well as display of detected garbage input.

![image: messages all](https://www.dropbox.com/s/nra9m9jb3lwwvj2/messages_all.png?dl=0)

The bottom left area is used to create and send messages of the protocol. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add.png" width=20> button can be used to create and configure new single message. The <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add_raw.png" width=20> button can be used to create new message(s) out of raw data dump.

![image: messages all](https://www.dropbox.com/s/sxsgimf3aeesm74/messages_send.png?dl=0)

When <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add.png" width=20> is clicked, new dialog pops up where the selected protocol message can be chosen and values configured.

![image: edit message](https://www.dropbox.com/s/2v75ncf7no1e8k9/message_edit.png?dl=0)

The bottom right area allows selection of the wrapping "transport" information to be displayed above

![image: transport info](https://www.dropbox.com/s/png635ambw18obq/message_transport.png?dl=0)

or raw bytes of the serialised message:

![image: raw byes](https://www.dropbox.com/s/4hp51hqnd13g1mt/message_raw.png?dl=0)

The top left area allows to configure multiple sends of the same message. The "Initial delay" specifies the delay from the first sent of the previous message in the "send" list.

![image: repeat config](https://www.dropbox.com/s/rfqvve38a0qu4h7/message_edit_repeat.png?dl=0)

Once added, the newly created message is prefixed with configured delay and repetition information.

![image: repeat info ](https://www.dropbox.com/s/4r03anr12vk81bd/msg_repeat_info.png?dl=0)

The first number is the initial delay in **milliseconds**, second number is a period between sends also in **milliseconds**, and the third number is amount of times the message is going to be sent (0 means infinite).

The displayed messages in the top left area, which shows the traffic of the incoming / outgoing messages, are prefixed with the **timestamp** information.

![image: repeat info](https://www.dropbox.com/s/b7q6njz6ljfemr2/msg_timestamp_info.png?dl=0)

When <img src="https://github.com/arobenko/comms_champion/blob/master/comms_champion/app/cc_view/src/image/add_raw.png" width=20> is clicked, new dialog pops up where it is possible to provide dump of raw data. 

![image: rad data dialog](https://www.dropbox.com/s/gl2l4x1usaoyfj9/raw_data_dialog.png?dl=0)

The application will parse the data and try to create proper messages out of it. It can be useful when copy-pasting traffic dump from some debug terminal.

When any of the messages is newly added or selected, its info is displayed at the right half of the application window.

![image: msg info](https://www.dropbox.com/s/r0edkt6zaa0mw6a/selected_msg_info.png?dl=0)

The created messages can be saved into the files and loaded later when needed.

![image: msg save/load](https://www.dropbox.com/s/nipi8iu1lsyukg4/messages_save_load.png?dl=0)

## Starting CC_VIEW Application
The **bin** subdirectory contains installed scripts **cc_view.sh** for Linux and **cc_view.bat** for Windows. The scripts set environment variables to appropriate values and start **cc_view(.exe)** executable. The scripts as well as binary itself may receive several command line parameters. Use **-h** option for help. 

When the **cc_view** application is started without any additional parameters, it looks for **default.cfg** file in the **config** subfolder. If such exists, the plugins configuration from this files are loaded. In other words, in order to force loading custom plugins configuration file upon startup by default, save it as **default.cfg** in the **config** subdirectory.

## Visualising Protocols
As was mentioned earlier, both "socket" and "protocol" plugins must be selected for the **cc_view** tool to work properly. However, quite often there is only a need to visualise the message out of the available raw data. In this case, no connection to the real device is needed. The [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) provide two dummy sockets. One is "NULL Socket", which drops all the sent messages and does not produce any input. Another one is "Echo Socket", which immediately reports sent data as received one. It can be useful when developing new communication protocol and making sure both "read" and "write" functionalities of the messages are properly implemented.

# CC_DUMP
The [CommsChampion Tools](https://github.com/arobenko/comms_champion#commschampion-tools) provide another application, called **cc_dump**. It can be used to send the messages out of configuration files created by **cc_view** and record all the incoming messages into a file, which can be opened later with **cc_view** for visual analysis.