# TCP-Protocol-Analysis

## Objective

The objective of this lab is to capture and analyze TCP traffic using Wireshark, understand how TCP establishes reliable connections, and observe the 3-way handshake process. Additionally, the lab aims to help interpret key TCP fields such as ports, sequence numbers, and acknowledgments, as well as recognize and explain common TCP flags like SYN, ACK, FIN, and RST.

## OSI Model and TCP

1. TCP and UDP operate at the Transport Layer of the OSI model, enabling socket-to-socket communication.

2. UDP can be used for communication but does not provide acknowledgments, so delivery is not guaranteed.
3. TCP and UDP use IP addresses and ports to identify services; ports range from 0–65,535 (e.g., HTTP: 80, HTTPS: 443, SSH: 22, RDP: 3389).

4. TCP provides reliable communication by ensuring messages are delivered; if no acknowledgment (ACK) is received, it retransmits the data.

5. TCP establishes a connection before sending data using the three-way handshake, creating a reliable session.

<img width="601" height="503" alt="image" src="https://github.com/user-attachments/assets/42733532-a481-4d0c-bba8-589606247334" />

## TCP Three Way Handshake

1. The client sends a TCP packet with the SYN flag set, indicating it wants to establish a connection.

2. The server responds with a SYN-ACK packet, acknowledging the client’s request and signaling readiness to establish a connection.

3. The client sends an ACK packet, confirming the connection is established.

Connection Termination:

4. When the session is ending, a FIN (finish) packet is sent to gracefully close the connection.

<img width="1053" height="467" alt="image" src="https://github.com/user-attachments/assets/1caf4eba-6903-4a66-abc5-f3eee00532c3" />

## Most Common TCP Display FiltersTCP

These filters help you focus on specific TCP events or traffic in Wireshark, making analysis easier and faster.
Show all TCP packets for this lab:
- tcp.flags.syn == 1 : Show SYN packets (start of connection)
- tcp.flags.fin == 1 : Show FIN packets (end of connection)
- tcp.port == 80 : Show TCP packets on port 80
- ip.addr == 192.168.1.1 : TCP traffic to/from a specific host

  ## TCP: Show all TCP packets

  checked for TCP packets as shown below

<img width="1806" height="725" alt="image" src="https://github.com/user-attachments/assets/bb8e2068-f464-404e-bef8-19e88e5383c4" />

  tcp.flags.syn == 1 : Show SYN packets (start of connection)

  <img width="1454" height="727" alt="image" src="https://github.com/user-attachments/assets/3506a905-f7ab-4b84-92b0-8ac1c1cdc93f" />

  tcp.flags.fin == 1 : Show FIN packets (end of connection)

<img width="1551" height="789" alt="image" src="https://github.com/user-attachments/assets/9f5ebfb4-a39d-4091-ad48-ac569a4e3626" />


  tcp.port == 80 : Show TCP packets on port 80

<img width="1622" height="864" alt="image" src="https://github.com/user-attachments/assets/fbc93b6e-681b-4c08-ad78-5719c991ac9c" />


ip.addr == 192.168.1.1 : TCP traffic to/from a specific host 

<img width="1495" height="888" alt="image" src="https://github.com/user-attachments/assets/f9dbd503-4193-44cf-b0b6-2367e41b8a69" />

# Conclusion

TCP ensures reliable and ordered data delivery through mechanisms such as the three-way handshake and flow control. Understanding TCP flags is essential for tracking connection states, troubleshooting dropped or reset connections, and detecting abnormal behavior such as scanning or RST floods.
