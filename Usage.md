If you open the webgui, you find multiple areas for configuration of the software. First of all, here is a small explaination of what is going on in the background:

### Device listener

To get notified when a key was pressed or released, a listener has to be started. This includes the messages that are seen in the event card. So if you don't know which of the keyboards you are using and want to get a overview about what is going on, start listening to all devices. Then you can watch the events in the corresponding card.

### Key Mapping

If a key was pressed or released and a listener is listening on the device where the event happened, the listener can notify the Map. The Map contains the information about what should happen when a key is used. Currently you can only provide information abou which DMX channel and which sACN universe should be triggered. If the key was pressed, the DMx value is set to 100% and when the key is released the value switchs back to 0%.

If you set values to a keycode and keyboard-ID combination that is already used, the existing values will be overriden.

### sACN

To send out the sACN data you have to start a sACN output. An sACN output covers one universe and its settings. You can add an output with the option to send out via multicast and/or via unicast with mutliple destinations. If you use a universe that is already started, the values will be overriden.

### save configuration

To save the configuration that is set up, use the `Save Config` button. This will write the current setup to the `config.json` that will be created right next to the executable. An existing configuration will be overriden.

The configuration will automaticly loaded when the program starts.

If you have trouble with the configuration when the program starts, you can delete it and save it again.

### n-key rollover

Note that not every keyboard can handle mutiple key-presses at once. Try what you current keyboard can handle before using it in production.

