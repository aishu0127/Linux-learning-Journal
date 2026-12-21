# Day 03 – Apache2 Installation

## 1. Objective

The objective of this practical session is to install the Apache2 web server on Ubuntu Server and verify that the installation was successful.

## 2. Environment

| Component | Details |
|---|---|
| Host OS | macOS |
| Virtualization | UTM |
| Guest OS | Ubuntu Server ARM64 |
| Web Server | Apache2 |
| Shell | Bash |

## 3. Topics Covered

- Understanding Apache2 web server
- Updating Ubuntu package repositories
- Installing Apache2
- Checking Apache2 installation
- Verifying Apache2 service status
- Testing the default Apache web page

## 4. Practical Exercises

### Step 1 – Update Package Lists

```bash
sudo apt update
```

This command refreshes the package information available from Ubuntu repositories.

### Step 2 – Install Apache2

```bash
sudo apt install apache2 -y
```

This command installs the Apache2 web server.

### Step 3 – Verify Apache2 Installation

```bash
apache2 -v
```

This displays the installed Apache version.

### Step 4 – Check Apache2 Service Status

```bash
sudo systemctl status apache2
```

Check whether the service is active and running.

Press `q` to exit the status screen.

### Step 5 – Find the Server IP Address

```bash
hostname -I
```

Note the IP address displayed by your Ubuntu Server.

### Step 6 – Test Apache2 in a Browser

On your Mac, open Chrome and enter:

```text
http://YOUR_SERVER_IP
```

Replace `YOUR_SERVER_IP` with the actual IP address of your Ubuntu Server.

If networking is configured correctly, the default Apache2 Ubuntu page should appear.

## 5. Commands Reference

| Command | Purpose |
|---|---|
| `sudo apt update` | Updates package lists |
| `sudo apt install apache2 -y` | Installs Apache2 |
| `apache2 -v` | Displays Apache version |
| `sudo systemctl status apache2` | Checks service status |
| `hostname -I` | Displays server IP address |

## 6. Screenshots and Evidence

Screenshots are stored in:

`screenshots/day-03-apache2-installation/`

### 1. Ubuntu Package Update

![Package Update](../screenshots/day-03-apache2-installation/01-ubuntu-package-update.png)

### 2. Apache2 Installation

![Apache2 Installation](../screenshots/day-03-apache2-installation/02-apache2-installation.png)

### 3. Apache2 Version and Service Status

![Apache2 Status](../screenshots/day-03-apache2-installation/03-apache2-version-and-status.png)

### 4. Apache2 Default Web Page

![Apache2 Default Page](../screenshots/day-03-apache2-installation/04-apache2-default-webpage.png)

## 7. What I Learned

- How to update Ubuntu package repositories.
- How to install Apache2 using APT.
- How to check the installed Apache version.
- How to verify the Apache2 service status.
- How to access the default Apache web page.

## 8. Challenges Faced

Document any installation errors, network problems, or troubleshooting steps encountered during this practical session.

## 9. Project Status

**Status:** In Progress

## 10. Conclusion

Successfully completing this practical session will provide hands-on experience installing a web server on Ubuntu Server. This is an important foundation for learning Linux server administration and service management.
