# Mosquitto MQTT-Broker

## Python MQTT Client
* Install MQTT library: `pip install paho-mqtt`

### Python MQTT Client - Publish
**Sample:**
```
import paho.mqtt.client as mqtt
from random import randrange, uniform
import time
import json.encoder

mqttBroker = "192.168.178.71"
client = mqtt.Client("Test_3")
client.connect(mqttBroker)

randNumber = uniform(20.0, 21.0)
msg = json.dumps({'activity':'none', 'topic':'Test_3', 'value':randNumber})
client.publish("test",msg)

print("Hallo" + msg)

```

### Python MQTT Client - Subscribe
**Sample:**
```
import paho.mqtt.client as mqtt
import time
import json.encoder

def on_message(client, userdata, message):
    print("Received message: ", str(message.payload.decode("utf-8")))

mqttBroker = "192.168.178.71"
client = mqtt.Client("Python_Test")
client.connect(mqttBroker)

client.loop_start()
client.subscribe("test")
client.on_message = on_message

time.sleep(30)

client.loop_start()

```

## ESP8266 C-Code
* Install library

### ESP8266 C-Code MQTT Client - Publish
```


```

### ESP8266 C-Code MQTT Client - Subcribe
```

```