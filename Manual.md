## Table of Contents
* [Introduction](#Introduction)
* [Features](#Features)
* [Sections](#Sections)
* [Requirements](#Requirements)

## Introduction
This is an SSH client developed to simplify the investigation of possible troubles of BnR Linux based hw as T-series, C-series. You can either take a single system overview snapshot or take it cyclically for a longer time period. So it is useful for investigation e.g. of possible memory leaks. <b>SSH ppt image must be installed on this target</b>. It is developed and maintained by the author of this app but is not an official B&R product. 
***
**Note:** _If you want to run only the app without Python installation, please download <b>SSHClient.exe</b> from folder dist. It is a single package (portable) with all dependencies created for Windows OS. So this runs out of the box._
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
This contains the main functionality of the application, it is used for handling connection to host, taking single system snapshots as well as cyclical ones.
* Host IP address: IP address of a host with SSH server
* Button - Connect/Disconnect: connect/disconnect to host
* Button - Take a snapshot: takes a single complete system snapshots
* Button - Start/Stop time: starts/stops cyclical system snapshots
* Time: a period of cyclical snapshots
* Button - Clear all: 

### Pages navigation
about
* Memory
* Disk usage
* CPU usage
* Dmesg
* Journal
* Command
### Page content with local functionality
about
* Chart
* Add
* Remove
* Clear
### Application menu
about
* File
* About
