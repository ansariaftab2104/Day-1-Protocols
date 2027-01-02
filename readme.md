<!-- Protocols -->

1. HTTP
2. HTTPS
3. WebSocket
4. SMTP
5. DNS
6. TCP
7. FTP
8. UDP

- HTTP/HTTPS: Web communication.
- WebSocket: Real-time communication.
- SMTP: Sending emails.
- DNS: Domain name to IP address.
- TCP: Reliable data transmission.
- FTP: File transfer.
- UDP: Fast, connectionless data transmission.

Summary of Networking Protocols

1. HTTP (Hypertext Transfer Protocol)

- Used for communication between clients and servers.
- Transfers data such as HTML, JSON, images and videos.
- Stateless protocol.
- Uses methods like GET, POST, PUT, PATCH and DELETE.
- Default port: 80.

2. HTTPS (Hypertext Transfer Protocol Secure)

- Secure version of HTTP.
- Encrypts communication using TLS.
- Protects sensitive information such as passwords and payment details.
- Default port: 443.

3. WebSocket

- Enables real-time, two-way communication between client and server.
- Keeps a persistent connection open.
- Both client and server can send messages independently.
- Commonly used in chat applications, live notifications and multiplayer games.
- Default port: 80 (WS) / 443 (WSS).

4. SMTP (Simple Mail Transfer Protocol)

- Used to send emails between mail servers and from email clients to mail servers.
- Works with email services such as Gmail and Outlook.
- Common ports: 25, 587 and 465.

5. DNS (Domain Name System)

- Converts domain names into IP addresses.
- Helps browsers locate the correct server.
- Example: google.com → server IP address.
- Common port: 53.
- Uses both UDP and TCP.

6. TCP (Transmission Control Protocol)

- Provides reliable communication between devices.
- Connection-oriented protocol.
- Ensures data arrives in order.
- Handles retransmission of lost data.
- Used by HTTP, HTTPS, FTP and SMTP.

7. FTP (File Transfer Protocol)

- Used to transfer files between computers over a network.
- Supports uploading and downloading files.
- Traditional FTP does not encrypt data.
- Common ports: 20 and 21.

8. UDP (User Datagram Protocol)

- Connectionless communication protocol.
- Faster with lower overhead than TCP in many situations.
- Does not guarantee delivery or packet order.
- Used in online gaming, video streaming and DNS queries.

<!-- How Internet Works -->

       USER
         |
         v
      BROWSER
         |
         v
        DNS
         |
         v
       ROUTER
         |
         v
        ISP
         |
         v
      INTERNET
         |
         v
       SERVER
         |
         v
      DATABASE
         |
         v
       SERVER
         |
         v
      RESPONSE
         |
         v
      BROWSER

- Frontend (React): Sends requests to the backend.
- Backend (Node.js + Express): Receives requests and processes business logic.
- Database (MongoDB / SQL): Stores and retrieves information.
- Internet: Allows these systems to communicate.

<!-- HTTP status codes -->
 
Code	Meaning
200     OK
201     Created
204     No Content
301     Moved Permanently
400     Bad Request
401     Unauthorized
403     Forbidden
404     Not Found
500     Internal Server Error
502     Bad Gateway
503     Service Unavailable

