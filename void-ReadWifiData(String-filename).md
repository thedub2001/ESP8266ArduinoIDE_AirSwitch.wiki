Reads the data line by line in the "filename" file and stores it into (in order) :  
- APssid (Access point name of the ESP8266)
- APpwd (Password of this access point)
- STssid (Name of the access point to connect to)
- STpwd (Password of the access point to connect to)

Next it verifies that APssid isn't empty or it will use the initAPssid string with the initAPpwd password

Then it verifies that STssid isn't empty or it will use the initSTssid string with the initSTpwd password

> More security can be added in verifying the data in the text file