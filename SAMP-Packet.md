# SAMP Packet
This packet is used by samp client gui to interface with the server.\
Reference: [wiki.sa-mp.com/wiki/Query_Mechanism](https://wiki.sa-mp.com/wiki/Query_Mechanism)
## Header
The type can have one of the following values:
* 'i': server information
* 'r': rules
* 'c': basic players information
* 'd': detailed players information
* 'p': ping
![](https://raw.githubusercontent.com/abdalmoez/python-samp-server/master/doc/packet.samp.header.png)
## Body
### Server information
![](https://raw.githubusercontent.com/abdalmoez/python-samp-server/master/doc/packet.samp.body.info.png)
### Rules
![](https://raw.githubusercontent.com/abdalmoez/python-samp-server/master/doc/packet.samp.body.rules.png)
### Basic players information
![](https://raw.githubusercontent.com/abdalmoez/python-samp-server/master/doc/packet.samp.body.basicplayers.png)
### Detailed players information
![](https://raw.githubusercontent.com/abdalmoez/python-samp-server/master/doc/packet.samp.body.detailedplayers.png)
### Ping
Not found yet!
## Example of getting content
Input: `b"SAMP\x7f\x00\x00\x01\xd2\x04i" <==> [83, 65, 77, 80, 127, 0, 0, 1, 210, 4, 105]` \
Output: `b'SAMP\x7f\x00\x00\x01\xd2\x04i\x00\x00\x00d\x00\x17\x00\x00\x00Roleplay Server [0.3.7]\r\x00\x00\x00GameMode Name\x07\x00\x00\x00English'`


