# ESP8266ArduinoIDE_AirSwitch wiki!

## Routines
- SPIFFS Files system
  - String formatBytes()
  - String getContentType()
  - bool handleFileRead()
  - void handleFileList()
- Internal file handling
  - [void ReadWifiData()][rwd]
  - void WriteWifiData()
  - void WriteSerialData()
  - void WriteHomeData()
- Sensors treatment
  - void RGB()
  - void writeR1()
  - void currentRead()
  - void dhtRead()
- String elaboration
  - String wifiscan()
  - String wifistate()
  - String wifiparam()
  - String macstr()
  - String macaddress()
  - String dhtjson()
  - String currentjson()
  - String iotDBjson()
  - String iotDBget()
- Networks connection
  - void sort()
  - void WifiToVars()
  - void APconnect()
  - void STconnect()
  - void MDNSstart()
- Websockets events
  - void webSocketEvent()
- Timer interrupt
  - void timerCallback()
- Home connection handling as a server to client
  - void listenClient()
  - void sendDataClient()

## Void setup
## Void loop



[rwd]: <https://github.com/thedub2001/ESP8266ArduinoIDE_AirSwitch/wiki/void-ReadWifiData%28String-filename%29>