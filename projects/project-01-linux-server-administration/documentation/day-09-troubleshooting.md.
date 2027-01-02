# Day 09 – Linux Server Troubleshooting

## Objective

The objective of this practical was to understand Linux server troubleshooting by investigating Apache service failures, file permission problems and system logs. I practised identifying errors, analysing their causes and applying appropriate solutions.

## Environment

- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 09 – Troubleshooting
- Web Server: Apache2

## Tasks Performed

### 1. Apache Service Troubleshooting

- Checked Apache service status using `systemctl status apache2`.
- Tested Apache configuration using `apache2ctl configtest`.
- Identified an invalid Apache configuration directive.
- Disabled the invalid configuration and restarted Apache.
- Verified that Apache returned to an active state.

### 2. File Permission Troubleshooting

- Created a test directory inside `/var/www/html`.
- Created a test HTML file.
- Restricted directory permissions using `chmod 700`.
- Observed an HTTP 403 Forbidden response.
- Corrected permissions using `chmod 755`.
- Verified successful access using curl.

### 3. System Log Analysis

Used the following commands to investigate Apache logs:

- `journalctl -u apache2`
- `journalctl -u apache2 -n 30 --no-pager`
- `tail -n 30 /var/log/apache2/error.log`
- `tail -n 30 /var/log/apache2/access.log`

## Commands Practised

| Command | Purpose |
|---|---|
| systemctl status | Check service status |
| systemctl restart | Restart Apache |
| apache2ctl configtest | Test Apache configuration |
| a2enconf | Enable Apache configuration |
| a2disconf | Disable Apache configuration |
| chmod | Modify file permissions |
| curl | Test HTTP responses |
| journalctl | View system logs |
| tail | View recent log entries |

## Problems Encountered and Solutions

| Problem | Solution |
|---|---|
| Invalid Apache configuration | Disabled the invalid configuration |
| Apache service restart failure | Corrected configuration and restarted Apache |
| HTTP 403 Forbidden | Corrected directory permissions |
| Need to investigate service errors | Checked journalctl and Apache error logs |

## Result

Successfully investigated and resolved simulated Apache service and file permission problems. Learned how to analyse system logs and verify service health using Linux troubleshooting commands.

## Conclusion

This practical improved my understanding of Linux server administration and troubleshooting. I learned how to identify service failures, investigate permission-related access issues, analyse Apache logs and restore normal server operation.

## Screenshots

The following screenshots demonstrate the practical troubleshooting activities performed during Day 09.

### 1. Apache Service Status and Configuration Test
![Apache service status](../screenshots/day-09-troubleshooting/01-apache-status-running-configtest.png)

### 2. Apache Configuration Error and Service Failure
![Apache configuration error](../screenshots/day-09-troubleshooting/02-invalid-config-service-failed.png)

### 3. Apache Configuration Fixed and Service Restored
![Apache service restored](../screenshots/day-09-troubleshooting/03-config-fixed-service-restored.png)

### 4. File Permission Troubleshooting – chmod 700
![File permission troubleshooting](../screenshots/day-09-troubleshooting/04-chmod-700-curl-url-typo.png)

### 5. File Permission Updated – chmod 755
![File permission updated](../screenshots/day-09-troubleshooting/05-chmod-755-curl-301-redirect.png)

### 6. Apache Service Logs Using journalctl
![Apache service logs](../screenshots/day-09-troubleshooting/06-journalctl-apache-logs.png)

### 7. Apache Error and Access Logs
![Apache error and access logs](../screenshots/day-09-troubleshooting/07-apache-error-and-access-logs.png)
