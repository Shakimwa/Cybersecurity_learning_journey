# 🏠 Home Network Setup and Configuration

## 📌 Project Overview

This project involves designing and configuring a simulated home network using Cisco Packet Tracer.

The network provides connectivity to multiple home devices through a wireless router, with an **ISP** connection, **DNS** server and Web Server to simulate internet services.

The project focuses on wireless router configuration, automatic IP addressing, network security, **DNS** resolution and accessing web services through a browser.

## 🎯 Project Objectives

The main objectives of this project were to:

- Configure a personalized wireless network name (**SSID**).
- Secure the wireless network using a password.
- Enable automatic IP address assignment using **DHCP**.
- Establish connectivity between the home network and an **ISP**.
- Configure **DNS** services for domain name resolution.
- Configure a Web Server to host a website.
- Verify website accessibility using a web browser.
- Provide basic protection against unauthorized network access.

## 🛠️ Tools and Equipment

**Software:**
- Cisco Packet Tracer

**Network Devices:**
- 1 **DSL** Modem
- 1 Wireless Home Router
- 1 **ISP** Cloud (Safaricom)
- 1 Cisco **2960**-**24TT** Switch
- 2 Desktop Computers
- 1 Laptop
- 1 **DNS** Server
- 1 Web Server (Google)

## 🌐 Network Topology

The network consists of two main sections:

**1. Home Network**

The home network consists of a wireless router connecting two desktop computers and a laptop. The router provides both wired and wireless connectivity and manages the local network.

**2. **ISP** and Server Network**

The **ISP** section consists of a **DSL** modem connected to a simulated Safaricom **ISP** cloud. A Cisco **2960** switch connects the **DNS** Server and Web Server to the **ISP**-side network.

![Network Topology](Screenshots/Network_Topology.png)

## ⚙️ Configuration and Implementation

### 1. Network Setup

- I designed the network topology using Cisco Packet Tracer.
- I connected the home devices to the wireless router.
- I connected the wireless router to the **DSL** modem.
- I established the connection between the modem and **ISP** cloud.
- I connected the **ISP**-side switch to the **DNS** and Web Servers.


### 2. Wireless Router Configuration

I configured the wireless router to provide connectivity to home devices.

The configuration included:

- Setting a customized Wi-Fi network name (**SSID**).
- Configuring wireless security.
- Setting up the router's **LAN** IP address as well us its Internet WAN IP address.
- Configuring the **DHCP** service.

### 3. DHCP Configuration

I enabled **DHCP** to automatically assign IP addresses to connected home devices.

This allows devices to obtain their network configuration without manually assigning IP addresses.

### 4. ISP Configuration

I configured the ISP as well inorder to ensure proper connectivity between the Home network (Router) and the Server-side network (Web and DNS servers)


### 5. DNS Server Configuration

Configured a **DNS** server to provide domain name resolution.

A **DNS** record was created for:

- **Domain Name:** google.com
- **Destination:** 192.168.10.11
  
This allows users to access the hosted website using a domain name instead of manually entering its IP address.

### 6. Web Server Configuration

Configured a Web Server to host a website within the simulated network environment.

The **HTTP** service was enabled to allow home devices to access the hosted webpage through a web browser.

## 🧪 Testing and Verification

The following tests were performed to verify the network functionality:

| Test | Result |
|---|---|
| Accessing the Web Server using its IP address | Successful |
| Accessing the Web Server using google.com | Successful |


Both direct IP access and domain name access were successfully demonstrated using a web browser.

**Note:** The domain `google.com` was configured within the Packet Tracer simulation to resolve to the project's own Web Server. This does not represent access to Google's actual website.

## 📸 Project Screenshots

### 1. Network Topology

![Network Topology](Screenshots/Network_Topology.png)

### 2. Wireless Router Configuration (Internet and Network Setup)

![Router Configuration](Screenshots/Wireless_Router_Configuration.png)

### 3. Wireless Security Settings

![Wireless Settings](Screenshots/Wireless_Security.png)

### 4. ISP Configuration

![**ISP** Configuration](Screenshots/ISP_Configuration.png)

### 5. DNS Server Configuration

![**DNS** Configuration](Screenshots/DNS_Server_Service.png)

![**DNS** Configuration](Screenshots/DNS_Server_IP_Configuration.png)

### 6. Web Server Configuration

![Web Server Configuration](Screenshots/Google_HTTP_Service.png)

![Web Server Configuration](Screenshots/Google_Server_IP_Configuration.png)

### 7. Browser Testing

![Browser Test](Screenshots/Web_Connectivity_Test.png)

## 📚 Skills and Concepts Practised

Through this project, I gained practical experience in:

- Wireless router configuration.
- **DHCP** and automatic IP addressing.
- **DNS** configuration and domain name resolution.
- Web Server configuration.
- **HTTP** and browser-based access to web services.
- Network topology design.
- **ISP** network simulation.
- Network connectivity testing.
- Cisco Packet Tracer.

## 💡 Key Takeaways

This project provided practical experience in designing and configuring a simulated home network.

It strengthened my understanding of how different networking devices and services work together to provide connectivity and access to web resources.

It also provided hands-on experience with **DHCP**, **DNS**, wireless networking and Web Server configuration.

---

**Author:** Shakimwa (Solomon Mwakisha)

**Category:** Computer Networking

**Software:** Cisco Packet Tracer

**Completion Date:** 25th December 2026


