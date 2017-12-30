# PSAK  

[![N|Solid](https://www.python.org/static/community_logos/python-powered-w-100x40.png)](https://nodesource.com/products/nsolid)
[![PSAK](https://img.shields.io/badge/PSAK-Open--Source-000000.svg)](https://github.com/Syslog777/psak/) [![GitHub forks](https://img.shields.io/github/forks/Syslog777/psak.svg)](https://github.com/Syslog777/psak/network) [![Github issues](https://img.shields.io/github/issues/Syslog777/psak.svg)](https://github.com/Syslog777/psak/issues) [![Python 3.6](https://img.shields.io/badge/Python-3.6-00BFFF.svg)](https://www.python.org/downloads/release/python-363/) [![License](https://img.shields.io/dub/l/vibe-d.svg)](https://github.com/Syslog777/psak/)

## PSAK Framework
PSAK is simple to intergrate with, provided a intermediate
understanding of software develpment and Python 3.

PSAK Package  | Description
------------- | -------------
psak_src | holds the psak project
exploit_modules | holds each psak exploit module package
setup.py | psak installation file 

### Adding modules to psak
* All code must closely follow the Google Python style at 
guide https://google.github.io/styleguide/pyguide.html
* Always add a __init__.py file to python packages or they will not be added to the 
project installation package list
* Specify a class for your exploit. This allows for a more dynamic system and adheres to
the psak framework
* Place your module package in psak_src.modules
* Do not add ```if __name__ == '__main__':
    main()``` to your module. That is solely for the main module located in psak_core.driver.psak
* In psak_core.driver.psak add the following in terms of sudo code to append to psak's arguments
```python3
 if sys.argv[1] == '--your-module'
    from modules.your_packages.your_core.your_module import YourClass
    yourObject = yourObject()
    yourObject.main_function()
```
* Use parser.add_argument('--your-module', help='help message') to add
a quick help message for your module

# Project intergration list

> Some of the tools that PSAK will implement will come from broken repositories. Before each tool is added, a stable fork of each individual tool will be required.
The majority of revisions will involve simple code such as updating shebangs and octal notation (Python).
  - [DHCPTakeover][dhcpTake]: a python module that sets up a dhcp server using Scapy
  - [MitmAP][mitmAP]: a python program to create a fake AP and sniff data
  - [SSH-mitm][sshMitm] SSH man-in-the-middle tool 
  - [TLS Prober][tlsprober]: a toolfor identifying the implementation in use by SSL/TLS servers
  - [Tplmap][tplMap]: exploit Code Injection and Server-Side Template Injection vulnerabilities
  - [WAFW00F][waf]: identifies and fingerprints Web Application Firewall (WAF) products.
  - [Finmap][finmap]: find, prepare, audit, exploit and even google automatically for local and remote file inclusion bugs within webapps in python
 - [NoSQLMap][NoSql]: audit as well as automate injection attacks while exploiting default configuration weaknesses in NoSQL databases and web applications using NoSQL
 - [Webscreenshot][webscrnshot]: A simple script to screenshot a list of websites, based on the url-to-image phantomjs script.
 - [Slowloris][slowloris]: an HTTP Denial of Service attack that affects threaded servers (Completed)
 - [DHCP-Starvation][DHCP-starvation]: DHCP starvation attack 
 - [Scapy-Attacks][Scapy-Attacks]: scapy based attack research (Intergration in progress)
 - [Ddos database][ddosd]: Ddos knowledge database ((Intergration in progress))
# Project payload list
> A list of frameworks to use to design deliverable payloads for penetration testers. 
- [PowerSploit][powersploit]: PowerSploit is a collection of Microsoft PowerShell modules that can be used to aid penetration testers during all phases of an assessment.
- [Offensive-Security Exploit database][exploit-database]: an official repository of The Exploit Database, a project sponsored by Offensive Security
- [DHCPig][dhcpig]: initiates an advanced DHCP exhaustion attack

   [ddosd]: <https://security.radware.com/ddos-knowledge-center/ddospedia/>
   [dhcpTake]: <https://github.com/david415/dhcptakeover>
   [powersploit]: <https://github.com/PowerShellMafia/PowerSploit>
   [waf]: <https://github.com/EnableSecurity/wafw00f>
   [tplMap]: <https://github.com/epinna/tplmap>
   [mitmAP]: <https://github.com/xdavidhu/mitmAP>
   [sshMitm]: <https://github.com/jtesta/ssh-mitm>
   [tlsprober]: <https://github.com/WestpointLtd/tls_prober>
   [finmap]: <https://github.com/kurobeats/fimap>
   [NoSql]: <https://github.com/codingo/NoSQLMap>
   [webscrnshot]: <https://github.com/maaaaz/webscreenshot>
   [exploit-database]: <https://github.com/offensive-security/exploit-database>
   [dhcpig]: <https://github.com/kamorin/DHCPig>
   [slowloris]: <https://github.com/gkbrk/slowloris>
   [DHCP-starvation]: <http://cabeggar.github.io/2016/02/21/DHCP-starvation-with-ScaPy/>
   [Scapy-Attacks]: <http://www.secdev.org/conf/scapy_csw05.pdf>

   