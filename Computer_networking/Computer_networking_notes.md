# Computer Networking

## Introduction to Computer Networking
**- Computer Networking** is the practice of connecting two or more computing devices so they can communicate and share resources.
Computer networks allow us to:

- Share file and information

- Communicate with other people

- Share resources such as printers

- Access the internet

- Exchange data between devices

## Types of Computer networks
1. **LAN(Local Area Network):** Connects devices within a small geographical area such as a home, school or office.
2. **MAN(Metropolitan Area Network):** Covers a large area such as a town or a city.
3. **WAN(Wide Area Network):** Covers a large geographical area. The internet is the best well known example.

## Networking Devices ##
**-Network Interface Card (NIC):** Gives a computer or phone a wired or wireless network connection and a unique MAC address.

**-Modem:** Converts signals between your ISP line and digital data your network can use.

- *Fiber (Optical / ONT):* Converts light signals over fiber-optic cables into digital data.

- *Cable modem:* Connects through a coaxial cable (the same line used for cable TV) and is widely used for high-speed home internet.

- *DSL modem:* Uses a standard copper phone line to carry data, often on frequencies separate from voice calls.

- *Satellite modem:* Connects through a dish and orbiting satellite, making it useful in remote areas without wired lines.




**-Switch:** Connects wired devices inside a Local Area Network (LAN) and forwards frames to the right MAC address rather than every port.

**-Router:** Connects separate networks—such as your LAN and the internet—and routes packets using IP addresses.

**-Wireless Access Point (WAP):** Broadcasts Wi-Fi from a wired network so wireless devices can join.

**-Wi-Fi:** Wireless networking technology that uses radio waves to connect devices—like phones, laptops, and smart TVs—to the internet or each other without cables

## SIMPLE HOME NETWORK SETUP ##
- The Internet service provider provides internet to a house via Cable television or Telephone lines
- You connect those external wires to the modem; it could be a cable or DSL modem.
- You connect the modem to the home router's internet port.
- Configure the router using a web browser on one of the connected devices and it is now connected to the internet.
- Connect the devices to the router either using wired or wireless means.
- The router contains a DHCP server that assigns IP addresses to devices connected to the router.
- The router contains a built-in firewall that protects connected devices from being exposed while on the internet.
- The router also contains a built in wireless access point (WAP) and radio antennas which gives it its wireless connetion capabilities.

## Network Communication ##
### Network Protocols and Principles ###
1.**Method:** Before communication can begin, we may have to reach an agreement on the method used.

2.**Language:** Before communication can begin, we may have to reach an agreement on the language used.

3.**Confirmation:** Communication is successful when the intended message has been received and confirmed.

Network protocol charactertistics:
- Message Format: When a message is sent, it must use a specific format or structure.
- Message size: When a long message is sent from one host to another, it is necessary to break the message into smaller pieces so that the message can be delivered reliably.
- Timing: Timing determines the speed at which the bits can be transmitted across the network.
- Encoding: Messages sent across the network are first converted into bits by the sending host. Each bit is encoded into a pattern of sounds, light waves or electrical impulses depending on the network media over which the bits are transmitted. The destination host receives and decodes the signals in order to interpret the message.
- Encapsulation: It is the process of adding addressing information to the pieces of data that make up the message.Process of placing one message format inside another message format.
- Message pattern: Some messages require an acknowledgement before the next message can be sent.

**A standard** is is a set of rules that determines how something must be done. Networking and internet standards ensure that all devices connecting to the network implement the same set of rules or protocols in the same manner. Using standards, it is possible for different devices to send information to each other over the internet.

## Network Protocols ##
- **Ethernet Protocol:** Governs Network Interface card (NIC) to (NIC) communications in the same network.
- **Internet Protocol(IP):** Governs communication from initial to final destination; it makes sure information gets to its final destination whether it is from the same or different network
- **Transmission Control Protocol(TCP):** Ensures information arrives reliably.
- **Hypertext Transfer Protocol(HTTP):** Governs the transfer of HTML.
- **User Datagram Protocol(UDP):** It is a 'best effort' delivery system that does not require acknowledgment of receipt.
- **Domain Name System(DNS):** Resolves internet names to IP addresses.
- **Secure Shell(SSH):** Used to provide remote access to servers and networking devices.
- **Simple Mail Transfer Protocol(SMTP):** Sends email messages and attachments from clients to servers and from servers to other email servers.
- **Post Office Protocol(POP):** Used by email clients to receive email and attachment from a remote server.
- **Internet Message Access Protocol(IMAP):** Used by email clients to receive email and attachments from a remote server.
- **Dynamic Host Configuration Protocol(DHCP):** Used to automatically configure devices with IP addressing and other necessary information to enable them to communicate over the internet.
- **File Transfer Protocol(FTP):** Used for interactive file transfer between systems.


## Layered Models ##
Layered models help us visualize how the various protocols work together to enable network communications.
The layered model has many benefits:
- Assists in protocol design, because protocols that operate at a specific layer have defined information that they act upon and a defined interface to the layers above and below.
- Fosters competition because products from different vendors can work together.
- Enables technology changes to occur at one level without affecting the other levels.
- Provides a common language to describe networking functions and capabilities.

There are two basic types of models that we use to describe the functions that must occur in order for network communications to be successful:

**-Protocol model:** A model that describes the specific protocols used to enable communication between devices in a network. The TCP/IP model is a protocol model because it describes the functions that occur at each layer of protocols within the  TCP/IP suite.

**-Reference model:** A theoretical framework that explains how network communication should be organized into different layers. The primary purpose of this model is to aid in clearer understanding of the functions and processes necessary for network communications.

### Layers of TCP/IP Model ###
| TCP/IP MODEL LAYER | DESCRIPTION                                                                       |
|--------------------|-----------------------------------------------------------------------------------|
| Application        | Represents data to the user, plus encoding and dialog control                     |
| Transport          | Supports communication between various devices across diverse networks. |
| Internet           | Determines the best path through the network.                                     |
| Network Access     | Controls the devices and media that make up the network                           |


![TCP/IP Model](Screenshots/TCP_IP_Model.png)



### Layers of OSI Model ###
| OSI Model Layer | DESCRIPTION                                                                                                                                                                                                        |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Application     | Contains protocols used for process to process communications.                                                                                                                                                     |
| Presentation    | Provides for common representation of the data transferred between application layer services.                                                                                                                     |
| Session         | Provides services to the presentation layer to organize its dialogue and to manage its data exchange.                                                                                                              |
| Transport       | Defines services to segment, transfer and reassemble the data for individual communications between the end devices .                                                                                              |
| Network         | Provides services to exchange the individual pieces of data over the network between identified end devices                                                                                                        |
| Data Link       | The data link layer protocols describe methods for exchanging data frames between devices over a common media.                                                                                                     |
| Physical        | The physical layer protocols describe the mechanical , electrical, functional and procedural means to activate. maintain and de-activate physical connections for a bit transmission to and from a network device. |
 
### Comparison of OSI AND TCP/IP Model ###
| OSI Model Layer | TCP/IP Model| Protocol Data unit  |  Devices                                       |  Internet Protocol Suite
|-----------------|-------------|---------------------|------------------------------------------------|---------------------------------------------------------------------------------------|
|7. Application   | Application |   Data              | Layer 7 Firewall                               | HTTP, DNS, DHCP, FTP, Telnet, SSH, SMTP, POP, IMAP, NTP, SNMP, TLS/SSL, BGP, RIP, SIP |
|6. Presentation  |             |                     |                                                |                                                                                       |
|5. Session       |             |                     |                                                |                                                                                       |
|                 |             |                     |                                                |                                                                                       |
|4. Transport     | Transport   |  Segments           | Layer 4 Firewall                               | TCP, UDP                                                                              |
|3. Network       | Internet    |  Packets            | Router, Multilayer switch, Wireless Router     | IPV4, IPV6, ICMP, ICMPV6, IPSec, OSPF, EIGRP                                          |
|                 |             |                     |                                                |                                                                                       |
|2. Data Link     |NetworkAccess|  Frames             | Switch, Bridge, NIC, Wireless Access Point     | MAC, ARP, Ethernet 802.3, CDP, LLDP, HDLC, PPPC, DSL, L2TP, 802.11, SONET/SDH         |
|1. Physical      |             |  Bits               | Hub, NIC, Wireless Access Point, Wires         |                                                                                       |

- **Encapsulation** is from the *Application layer* going downwards to the *Physical layer* and **De-encapsulation** occurs from the *Physical layer* going upwards to the *Application layer*.

The key similarities are in the transport and network layers; however, the two models differ in how they relate to the layers above and below each layer:

- OSI Layer 3, the network layer, maps directly to the TCP/IP internet layer. This layer is used to describe protocols that address and route messages through an internetwork.
- OSI Layer 4, the transport layer, maps directly to the TCP/IP transport layer. This layer describes general services and functions that provide ordered and reliable delivery of data between source and destination hosts.
- The TCP/IP application layer includes several protocols that provide specific functionality to a variety of end user applications. The OSI model Layers 5, 6, and 7 are used as references for application software developers and vendors to produce applications that operate on networks.

Both the TCP/IP and OSI models are commonly used when referring to protocols at various layers. Because the OSI model separates the data link layer from the physical layer, it is commonly used when referring to these lower layers.

## Internet Protocol ##
- The IPv4 address is a logical network address that identifies a particular host.
- An example of an IPV4 Address: 192.168.10.10
- The subnet mask is used to identify the network on which the host is connected.

  ### IPv4 Unicast, Broadcast, and Multicast ###
 - **Unicast transmission** refers to one device sending a message to one other device in one-to-one communications.
 A unicast packet has a destination IP address that is a unicast address which goes to a single recipient.

IPv4 unicast host addresses are in the address range of 1.1.1.1 to 223.255.255.255. However, within this range are many addresses that are reserved for special purposes. 
 - **Broadcast transmission** refers to a device sending a message to all the devices on a network in one-to-all communications.

A broadcast packet has a destination IP address with all ones (1s) in the host portion, or 32 one (1) bits.
**Note:** IPv4 uses broadcast packets. However, there are no broadcast packets with IPv6.
- **Multicast transmission** reduces traffic by allowing a host to send a single packet to a selected set of hosts that subscribe to a multicast group.

A multicast packet is a packet with a destination IP address that is a multicast address. IPv4 has reserved the 224.0.0.0 to 239.255.255.255 addresses as a multicast range.


### Types of IPV4 Addresses ###
#### Public and Private IP addresses ####
**Public IPV4 addresses** are addresses which are globally routed between internet service provider routers. However, not all available IPV4 addresses can be used on the internet. There are blocks of addresses called **Private addresses** that are used by most organizations to assign IPV4 addresses to internal hosts. Private IPV4 addresses are not unique and can be used internally within any network.

**NOTE:** The long term solution to IPV4 address depletion was IPV6.
## Legacy Classful Addressing ##
- Class A (0.0.0.0/8 to 127.0.0.0/8) - Designed to support extremely large networks with more than 16 million host addresses. Class A used a fixed /8 prefix with the first octet to indicate the network address and the remaining three octets for host addresses (more than 16 million host addresses per network).
- Class B (128.0.0.0 /16 - 191.255.0.0 /16) - Designed to support the needs of moderate to large size networks with up to approximately 65,000 host addresses. Class B used a fixed /16 prefix with the two high-order octets to indicate the network address and the remaining two octets for host addresses (more than 65,000 host addresses per network).
- Class C (192.0.0.0 /24 - 223.255.255.0 /24) - Designed to support small networks with a maximum of 254 hosts. Class C used a fixed /24 prefix with the first three octets to indicate the network and the remaining octet for the host addresses (only 254 host addresses per network).
- Class D multicast block consisting of 224.0.0.0 to 239.0.0.0
- Class E experimental address block consisting of 240.0.0.0 - 255.0.0.0.

Classful addressing has a significant drawback which is that it wastes IP Addresses therefore Classless addressing was implemented.

## IPV6 Addresses ##
Due to depletion of IPV4 addresses, IPV6 addresses were implemented.

IPv6 addresses are 128 bits in length and written as a string of hexadecimal values. Every four bits is represented by a single hexadecimal digit; for a total of 32 hexadecimal values

IPv6 addresses are not case-sensitive and can be written in either lowercase or uppercase.

In IPv6, a hextet is the unofficial term used to refer to a segment of 16 bits, or four hexadecimal values. Each “x” is a single hextet which is 16 bits or four hexadecimal digits.






