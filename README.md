# VoIP PBX Lab using Asterisk and Linux

## Overview
This project is a basic VoIP PBX lab created using Asterisk on Ubuntu Linux inside VirtualBox. The lab was built to understand how VoIP communication works using SIP and RTP protocols.

The project demonstrates:
- SIP user configuration
- Internal VoIP calling
- Dialplan configuration
- Linux networking basics
- Basic VoIP troubleshooting

---

## Technologies Used
- Asterisk PBX
- Ubuntu Linux
- VirtualBox
- Zoiper Softphone
- SIP / RTP
- Linux Networking Commands

---

## Lab Architecture

Softphone (1001) → Asterisk Server → Softphone (1002)

---

## Features
- Configured SIP extensions
- Created internal dialplans
- Tested VoIP calls between users
- Practiced Linux service management
- Explored SIP registration and RTP traffic

---

## SIP Users Configured
| Extension | Purpose |
|-----------|----------|
| 1001 | User 1 |
| 1002 | User 2 |

---

## Important Configuration Files

### SIP Configuration
Location:
```bash
/etc/asterisk/sip.conf
