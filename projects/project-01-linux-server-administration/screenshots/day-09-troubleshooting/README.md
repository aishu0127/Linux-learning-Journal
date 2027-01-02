# Day 09 – Linux Troubleshooting Screenshots

This folder contains screenshots documenting the troubleshooting activities performed during Day 09 of the Linux Server Administration project.

## Screenshots

| No. | Screenshot File | Description |
|---|---|---|
| 01 | `01-apache-status-running-configtest.png` | Apache running and configuration syntax verified successfully. |
| 02 | `02-invalid-config-service-failed.png` | Invalid Apache configuration causing service restart failure. |
| 03 | `03-config-fixed-service-restored.png` | Invalid configuration disabled and Apache service restored. |
| 04 | `04-chmod-700-curl-url-typo.png` | Directory permission set to 700; curl test attempted. |
| 05 | `05-chmod-755-curl-301-redirect.png` | Directory permission changed to 755; curl returned HTTP 301 redirect. |
| 06 | `06-journalctl-apache-logs.png` | Apache service history showing failure and recovery. |
| 07 | `07-apache-error-and-access-logs.png` | Examination of Apache error and access logs. |

## Environment

- Operating System: Ubuntu Server
- Virtualization: UTM
- Project: Linux Server Administration
- Lab: Day 09 – Troubleshooting
- Web Server: Apache2

## Commands Practised

- `systemctl status apache2`
- `apache2ctl configtest`
- `systemctl restart apache2`
- `a2enconf`
- `a2disconf`
- `chmod`
- `curl`
- `journalctl`
- `tail`

## Learning Outcomes

- Identified Apache configuration errors.
- Investigated Apache service failures.
- Practised troubleshooting file permission problems.
- Analysed Apache service history.
- Examined Apache error and access logs.
- Learned how to restore Apache service functionality.

## Result

Successfully practised Linux server troubleshooting by investigating Apache service failures, permission-related issues and system logs.

**Status:** Day 09 – Completed
