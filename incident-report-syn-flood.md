# Cybersecurity Incident Report

Caleb Paris \| Google Cybersecurity Certificate scenario lab

## Type of Attack

The company's website could be down due to a possible DoS attack on the servers. The logs show an overwhelming amount of SYN requests being sent to the server, which is losing its ability to respond. Most likely this event is a SYN Flood Attack.

## How the Attack Affects the Website

When website visitors try to establish a connection with the web server, a three-way handshake occurs using the TCP protocol.

1.  Using the TCP protocol a client sends a SYN packet to the server

2.  Then the server reads the SYN request and sends back a SYN/ACK packet to the client

3.  Once it's sent back the client sends an ACK packet to the server creating the connection

When a malicious actor sends a large amount of SYN packets the server gets overwhelmed and loses its ability to respond.

## Log Analysis

The start of the logs show some normal activity that eventually turns into a single IP address sending multiple packets quickly. At a certain point no other users can request and send a SYN packet to the server, causing it to lose functionality.

## Recommendations

To help stop this from happening again, the company could turn on SYN cookies, limit how many requests one IP can send, and set the firewall to filter or block suspicious traffic.
