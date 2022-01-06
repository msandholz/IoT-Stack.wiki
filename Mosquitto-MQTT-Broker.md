``# Mosquitto MQTT-Broker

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
* In Arduino IDE: Werkzeuge -> Bibliotheksverwalter -> EspMQTTClient

### ESP8266 C-Code MQTT Client - Publish
```
#include <ESP8266WiFi.h>
#include <ArduinoJson.h>
#include <PubSubClient.h>

boolean debug = true;
const char* SSID = "....";            // Enter SSID here
const char* PASSWORD = "....";        // Enter Password here
String HOSTNAME = "ESP-MQTT";         // Enter Hostname here
const char* MQTT_SERVER = "....";     // Enter MQTT Broker here
String MQTT_TOPIC = "test";           // Enter MQTT TOPIC here
StaticJsonDocument<256> doc;
char json_msg[128];

WiFiClient espClient;
PubSubClient client(espClient);


void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);


  // setup WiFi-connection
  WiFi.begin(SSID, PASSWORD);
  WiFi.hostname(HOSTNAME);
  WiFi.mode(WIFI_STA);
  
  if(debug){Serial.print("Connecting to WiFi");}
  while (WiFi.status() != WL_CONNECTED) {
    delay(100);
    if(debug){Serial.print(".");}
  } 
  if(debug){
    Serial.print("connected! Local IP:");
    Serial.println(WiFi.localIP());
  }


  // setup MQTT communication 
  client.setServer(MQTT_SERVER, 1883);
  
  if(!client.connected()) {
    if(debug){Serial.print("Connecting to MQTT Broker");}
    while (!client.connected()) {
      client.connect(HOSTNAME.c_str());
      delay(100);
      if(debug){Serial.print(".");}
      }
    if(debug){Serial.println("connected!");}
  }
  client.loop();


  // build JSON object
  doc["topic"] = "Test_4";
  doc["cool_heat"] = 1;
  doc["top_temp"] = 49;
  doc["bottom_temp"] = 40;
  int msg_size = serializeJson(doc, json_msg);
   
  client.publish(MQTT_TOPIC, json_msg, msg_size);
}

void loop() { 

  // put your main code here, to run repeatedly:

}
```

### ESP8266 C-Code MQTT Client - Subscribe
```
#include <ESP8266WiFi.h>
#include <ArduinoJson.h>
#include <PubSubClient.h>

boolean debug = true; 
const char* SSID = "....";            // Enter SSID here
const char* PASSWORD = "....";        // Enter Password here
String HOSTNAME = "ESP-MQTT";         // Enter Hostname here
const char* MQTT_SERVER = "....";     // Enter MQTT Broker here

WiFiClient espClient;
PubSubClient client(espClient);


void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);


  // setup WiFi-connection
  WiFi.begin(SSID, PASSWORD);
  WiFi.hostname(HOSTNAME);
  WiFi.mode(WIFI_STA);
  
  if(debug){Serial.print("Connecting to WiFi");}
  while (WiFi.status() != WL_CONNECTED) {
    delay(100);
    if(debug){Serial.print(".");}
  } 
  if(debug){
    Serial.print("connected! Local IP:");
    Serial.println(WiFi.localIP());  
  }


  // setup MQTT communication 
  client.setServer(MQTT_SERVER, 1883);
  client.setCallback(callback);
}

void loop() {
 
  if(!client.connected()) {
    if(debug){Serial.print("Connecting to MQTT Broker");}
    while (!client.connected()) {
      client.connect(HOSTNAME.c_str());
      client.subscribe("test");
      delay(100);
      if(debug){Serial.print(".");}
      }
    if(debug){Serial.println("connected!");}
  }
  client.loop(); 
  
}


void callback(char* topic, byte* payload, unsigned int length) {
    
  StaticJsonDocument<256> doc;
  DeserializationError err = deserializeJson(doc, payload, length);

  if (err) {
    Serial.print("ERROR: ");
    Serial.println(err.c_str());
    return;
  }
  
  const char* msg_topic = doc["topic"];
  long cool_heat = doc["cool_heat"];
  long top_temp = doc["top_temp"];
  long bottom_temp = doc["bottom_temp"];

  Serial.println(msg_topic);
  Serial.println(cool_heat);
  Serial.println(top_temp);
  Serial.println(bottom_temp);
    
  //String json_msg;
  //for (byte i = 0; i < length; i++) {
  //      char tmp = char(payload[i]);
  //      json_msg += tmp;
  //  }
  //Serial.println(json_msg);    
}
```