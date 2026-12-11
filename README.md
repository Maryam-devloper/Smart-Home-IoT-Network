# Smart Home IoT Network Simulation
A Smart Home IoT network designed and simulated using **Cisco Packet Tracer 9.0.1**. The project connects smart appliances, sensors, security devices, renewable-energy components, and user devices through a Home Gateway. It also establishes routed connectivity between the home network and a remote university campus network.

## Project Overview
The aim of this project is to demonstrate how Internet of Things (IoT) devices can communicate, respond to conditions, and be managed through a centralized gateway.
The simulation combines smart-home automation with core computer networking concepts, including IP addressing, DHCP, wireless security, routers, and dynamic routing.

## Objectives
- Design a complete smart-home network around one Home Gateway.
- Register 34 smart devices on the Home Gateway.
- Configure 12 condition-based automation rules.
- Configure DHCP for automatic IP addressing.
- Set up password-protected WPA2 Wi-Fi.
- Connect smartphones and a tablet to the home wireless network.
- Include solar, wind, battery, and power-distribution components.
- Connect the home network to a remote campus through two routers using RIP.
- Organize devices into a room-based smart-home layout.

<img width="688" height="464" alt="image" src="https://github.com/user-attachments/assets/aaeb1ac5-b172-464e-8ec7-43d2549cc97d" />

## Network Components

| Component | Quantity | Purpose |
|---|---:|---|
| Home Gateway | 1 | IoT registration, DHCP, Wi-Fi and automation |
| Cisco 2911 Routers | 2 | Home-to-campus routing |
| IoT Switch | 1 | Wired IoT device connectivity |
| Power Distribution Device | 1 | Renewable-energy model |
| IoT devices | 37 components | Sensors, actuators and power sources |
| Registered IoT devices | 34 | Connected to the Home Gateway |
| Laptop | 1 | Remote campus access |
| Smartphones | 2 | Home network access |
| Tablet PC | 1 | Home network access |

## Smart Home Zones
The devices are organized according to their locations and functions:
- **Room 1:** Fan, door, window, motion detector and wind detector.
- **Room 2:** Fan, light, door and motion detector.
- **Kitchen:** Smoke detector, fire sprinkler, blower, siren and door.
- **Living Room:** Air conditioner and additional door.
- **Server and Network Rooms:** Home Gateway, Router0 and room doors.
- **Garage:** Garage door, webcam and motion detector.
- **Garden:** Humidity monitor, lawn sprinkler and drying fan.
- **Main Gate:** Gate door, motion detector, webcams and street lamps.
- **Renewable Energy Zone:** Solar panel, wind turbine, battery and power meter.
- **Remote Campus:** Router1 and laptop.
- **Home Network:** Two smartphones and one tablet.

## Network Configuration
### Home Network
- Home Gateway LAN address: `192.168.25.1/24`
- DHCP address pool: `192.168.25.100` to `192.168.25.149`
- Wireless network name (SSID): `Asifa`
- Wireless security: WPA2
The smartphones and tablet connect to the home Wi-Fi and receive their IP addresses through DHCP.

### Router Connectivity
- Two Cisco 2911 routers are used.
- Router0 connects the home side to the gateway.
- Router0 and Router1 connect through a `10.0.0.0/8` network.
- Router1 provides connectivity to the remote campus laptop.
- RIP is used for dynamic routing between the routers.

## IoT Automation
The project includes **12 condition-based automation rules** for different smart-home functions.
The rules cover:
- Comfort and appliance control.
- Motion-based security.
- Garden watering and humidity conditions.
- Fire detection and safety responses.
The automation follows the general logic:  `IF a condition occurs → THEN perform an action`
For example, a smoke detection condition can trigger a configured fire-safety response. The exact actions depend on the rules configured in the Packet Tracer simulation.

## Project Scope and Limitations
- Developed and tested in Cisco Packet Tracer 9.0.1.
- Represents a simulated smart-home and campus network.
- Does not include physical IoT hardware.
- Does not use real cloud services.
- Does not implement real-world security certificates.
- Remote management is demonstrated within the simulation, not through an actual deployed home network.

## How to Open the Project
1. Install Cisco Packet Tracer 9.0.1 or a compatible version.
2. Download or clone this repository.
3. Open `Smart_Home_IoT_Network.pkt` in Cisco Packet Tracer.
4. Explore the topology, device configurations, gateway registrations and automation rules.


## Author
Developed as an academic Computer Communication and Networking (CCN) / IoT project.
