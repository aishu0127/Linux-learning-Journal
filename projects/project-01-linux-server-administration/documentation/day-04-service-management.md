# Day 04 – Linux Service Management

## 1. Objective

The objective of this practical is to understand Linux service management using the `systemctl` command in Ubuntu Server.

This lab covers starting, stopping, restarting, enabling and checking the status of services.

## 2. Environment

- Host OS: macOS
- Virtualization: UTM
- Guest OS: Ubuntu Server (ARM64)
- Hostname: linux-server
- Username: aishwarya
- Service used: Apache2

## 3. Introduction

`systemctl` is a command-line utility used to manage services in Linux systems that use systemd.

Services are background processes that provide different functionalities to the operating system.

Apache2 is used in this practical to understand how Linux services can be controlled and monitored.

## 4. Commands Performed

### A. Check Service Status

Command:

```bash
sudo systemctl status apache2
```

Purpose: Checks whether the Apache2 service is currently running or stopped.

Expected result: `active (running)`.

### B. Stop Apache2 Service

Command:

```bash
sudo systemctl stop apache2
```

Purpose: Stops the Apache2 service.

Verification:

```bash
sudo systemctl status apache2
```

Expected result: `inactive (dead)`.

### C. Start Apache2 Service

Command:

```bash
sudo systemctl start apache2
```

Purpose: Starts the Apache2 service.

Verification:

```bash
sudo systemctl status apache2
```

Expected result: `active (running)`.

### D. Enable Apache2 Service

Command:

```bash
sudo systemctl enable apache2
```

Purpose: Configures Apache2 to start automatically when the system boots.

Verification:

```bash
sudo systemctl is-enabled apache2
```

Expected result: `enabled`.

### E. Restart Apache2 Service

Command:

```bash
sudo systemctl restart apache2
```

Purpose: Stops and starts the Apache2 service again.

Verification:

```bash
sudo systemctl status apache2
```

Expected result: `active (running)`.

## 5. Additional Verification

Check whether Apache2 is active:

```bash
sudo systemctl is-active apache2
```

Check whether Apache2 is enabled:

```bash
sudo systemctl is-enabled apache2
```

## 6. Screenshots

### 1. Apache2 Service Stopped

![Apache2 stopped](../screenshots/day-04-service-management/01-apache-stop-service.png)

### 2. Apache2 Service Started

![Apache2 started](../screenshots/day-04-service-management/02-apache-start-service.png)

### 3. Apache2 Service Enabled

![Apache2 enabled](../screenshots/day-04-service-management/03-apache-enable-service.png)

### 4. Apache2 Service Restarted

![Apache2 restarted](../screenshots/day-04-service-management/04-apache-restart-service.png)

## 7. What I Learned

- Learned how to manage Linux services using `systemctl`.
- Understood the difference between starting and enabling a service.
- Practised stopping and restarting Apache2.
- Learned how to verify service status.
- Understood how services can be configured to start automatically during system boot.

## 8. Conclusion

Successfully completed the Linux Service Management practical using Ubuntu Server.

Practised managing the Apache2 service using systemctl commands and verified that the service was active and enabled.

**Status: Completed**
