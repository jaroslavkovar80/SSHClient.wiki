## Table of Contents
* [Introduction](#Introduction)
* [Features](#Features)
* [Sections](#Sections)
* [Export](#Export)
* [Requirements](#Requirements)

<a name="Introduction"></a>
## Introduction
This is an SSH client developed to simplify the investigation of possible troubles of BnR Linux based hw as T-series, C-series. You can either take a single system overview snapshot or take it cyclically for a longer time period. So it is useful for investigation e.g. of possible memory leaks. <b>SSH ppt image must be installed on this target</b>. It is developed and maintained by the author of this app but is not an official B&R product. 
***
**Note:** _If you want to run only the app without Python installation, please download [<b>SSHClient.exe</b>](https://github.com/jaroslavkovar80/SSHClient/blob/master/dist/SSHClient.exe) from folder dist. It is a single package (portable) with all dependencies created for Windows OS. So this runs out of the box._
***

<a name="Features"></a>
## Features

* Memory overview (table + chart)
* Disk usage overview (table)
* CPU usage overview (table)
* dmesg logger
* journal
* manual command execution
* export to excel

<a name="Sections"></a>
## Sections

The design of the application is split to 4 main sections:
* A - main taskbar
* B - pages navigation
* C - page content with local functionality
* D - application menu

![](https://github.com/jaroslavkovar80/SSHClient/blob/master/UML/wiki/6.png)

### Main taskbar
This section contains the main functionality of the application, it is used for handling connection to host and taking single system snapshots as well as cyclical ones.
* **Host IP address**: IP address of a host with SSH server
* **Button - Connect/Disconnect:** connect/disconnect to host
* **Button - Take a snapshot:** takes a single complete system snapshots
* **Button - Start/Stop time:** starts/stops cyclical system snapshots
* **Time:** a period of cyclical snapshots
* **Button - Clear all:** 

### Pages navigation
Pages navigation bar.
* **Memory**: Memory usage overview, more info about command https://www.a2hosting.com/kb/developer-corner/linux/determining-a-servers-memory-usage/ 
* **Disk usage**: Disk usage overview, more info about command https://www.webhostface.com/kb/knowledgebase/ssh-df-command/
* **CPU usage**: Process overview and cpu usage, more info about command https://www.webhostface.com/kb/knowledgebase/ssh-ps-command/
* **Dmesg**: Messages from drivers,hw and from kernel, more info about command https://www.howtogeek.com/449335/how-to-use-the-dmesg-command-on-linux/
* **Journal**: With journalctl, you can read logs, monitor the logs in real time, filter the logs based on time, service, severity and other parameters, more info about https://linuxhandbook.com/journalctl-command/
* **Command**
### Page content with local functionality
Each page has its own local buttons and actions of them are used only for an active page. 
* **Chart:** show records using chart
* **Add**: record single snapshots only for an active page
* **Remove:** remove a selected line from a table overview of an active page
* **Clear:** remove all lines from a table overview of an active page
### Application menu

* **File:** export to excel file and close application
* **About:** show about window

<a name="Export"></a>
## Export to Excel
Table content from all pages can be exported as raw values in format for Excel. For each page in the application, a new Excel sheet is created. Excel format was selected because this tool can be used for data filtering or visualization in charts.

<a name="Requirements"></a>
## Requirements
**SSH PPT image must be installed on a target**. For more info ask at 2nd level HMI support. 

The implementation itself is based on

* Python 3.9 + packages
* PyQT 5 + PyQTChart
* Paramiko (SSH client)

If you want to run only the app without Python installation, please download [SSHClient.exe](https://github.com/jaroslavkovar80/SSHClient/blob/master/dist/SSHClient.exe) from folder dist. It is a single package (portable) with all dependencies created for Windows OS. So this runs out of the box.
