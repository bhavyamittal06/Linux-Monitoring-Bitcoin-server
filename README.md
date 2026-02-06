# Linux-Monitoring-Bitcoin-server
I made a linux monitoring bitcoin server to monitor bitcoin node , alert systems and to monitor bitcoin frequency in a linux server . I used Amazon linux to make this . 
While creating this linux monitoring for bitcoin i focus on learning instead of directrly using existing tools 
-> I started with AWS services 
-> learnt how linux exposes to system metrices 
-> practise monitoring 
-> gains on hand experience on  troubleshooting and obervability basics 
## Features

- CPU usage monitoring
- Memory usage tracking
- Disk usage checks
- Process-level insights
- Terminal-based output
- Lightweight and easy to run
## Tech Stack

- Linux (Amazon Linux / Ubuntu)
- Python
- psutil
- Bash / terminal utilities
## How it works

The script collects system metrics using Linux system interfaces and Python libraries.
It periodically:
1. Reads CPU and memory statistics
2. Checks disk usage across mounted volumes
3. Collects basic process information
4. Displays the data in a readable terminal format
