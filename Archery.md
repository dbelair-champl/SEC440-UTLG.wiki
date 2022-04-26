# Setup
## Pre-install Requirements
* Python3 & pip
* OpenVAS
* OWASP Zap
* Burp Scanner
* SSLScan
* Nikto
* NMAP Vulners

1. Update the package index on your Ubuntu 20.04 Machine.

> `sudo apt update`
### Python3 & pip
1. If your machine does not have python3 preinstalled use apt-get to install it.

> `sudo apt-get install python3`

2. And do the same for pip.

> `sudo apt-get install python3-pip`
### OpenVAS
1. Use apt-get to install OpenVAS

> `sudo apt-get install openvas`
### OWASP ZAP
1. wget the package from the OWASP ZAP webpage.

> `sudo wget github.com/zaproxy/zaproxy/releases/download/v2.11.1/ZAP_2.11.1_Linux.tar.gz`
2. unpack the .gz file you just downloaded.

> `tar svzf ZAP_2.11.1_Linux.tar.gz`
### Burp Scanner
1.  Burp Suite requires java so check to see if java is already installed on your machine.

> `java -version`
2. If not, use apt-get to install java.

> `sudo apt-get install openjk

> `sudo`
### SSLScan
1. 

> `sudo`
### Nikto
1. Use apt-get to install Nikto.

> `sudo apt-get install nikto`
### NMAP Vulners
1. Use apt-get to install nmap. the vulners.nse fill will automatically come with nmap.

> `sudo apt-get install nmap`

## Archery Installation
1. Once all of the prerequisite programs have been installed clone the archerysec github repository to your machine.

> `git clone https://github.com/archerysec/archerysec.git`
2.

