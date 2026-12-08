
# Lab 11 – Linux Networking Fundamentals

## Objective
To understand and practice basic Linux networking commands used to inspect network interfaces, test connectivity, communicate with web servers, and monitor network sockets.

## Commands Covered
- ip
- ping
- curl
- ss

## 1. IP Command

The ip command is used to view and manage network interfaces, IP addresses, and routing information.

### Commands

```bash
ip addr
ip -br addr
ip route
```

### Explanation
- `ip addr` displays network interfaces and IP addresses.
- `ip -br addr` displays network information in brief format.
- `ip route` displays the routing table.

## 2. PING Command

The ping command checks network connectivity between devices.

### Commands

```bash
ping -c 4 google.com
ping -c 4 8.8.8.8
```

### Explanation
- `ping` sends network packets to a destination.
- `-c 4` sends four packets.
- The output displays response time and packet loss.

## 3. CURL Command

The curl command is used to transfer data and communicate with web servers through URLs.

### Commands

```bash
curl https://example.com
curl -I https://example.com
```

### Explanation
- `curl` retrieves website content.
- `curl -I` displays HTTP response headers.
- HTTP status 200 indicates a successful response.

## 4. SS Command

The ss command displays network socket information and active listening services.

### Commands

```bash
ss -tuln
ss -tul
sudo ss -tulpn
```

### Explanation
- `-t` displays TCP sockets.
- `-u` displays UDP sockets.
- `-l` displays listening sockets.
- `-n` displays numeric addresses and ports.
- `-p` displays associated processes where permitted.

## Practical Tasks
1. Identify the IP address of the Ubuntu system.
2. Identify the active network interface.
3. Check the default gateway.
4. Test connectivity to Google.
5. Retrieve website content using curl.
6. Check HTTP response headers.
7. Identify listening TCP and UDP ports.

## What I Learned
- How to inspect IP addresses and network interfaces.
- How to check network connectivity using ping.
- How to communicate with web servers using curl.
- How to inspect listening ports and network sockets using ss.
- Basic understanding of Linux networking and troubleshooting.

## Screenshots

### 1. IP Address Information
![IP Address Information](../screenshots/lab-11-linux-networking-fundamentals/01-ip-address.png)

### 2. Ping Connectivity Test
![Ping Connectivity Test](../screenshots/lab-11-linux-networking-fundamentals/02-ping-connectivity.png)

### 3. Curl HTTP Response
![Curl HTTP Response](../screenshots/lab-11-linux-networking-fundamentals/03-curl-response.png)

### 4. SS Network Sockets
![SS Network Sockets](../screenshots/lab-11-linux-networking-fundamentals/04-ss-network-sockets.png)

## Conclusion

This lab provided practical experience with essential Linux networking commands. These commands are useful for network troubleshooting, server administration, cloud support, and cybersecurity.
