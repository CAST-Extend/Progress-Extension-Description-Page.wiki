Welcome to the Progress-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Progress Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
This extension analyzes Progress 4GL or OpenEdge applications. The Extension should be used in the following situation:
The application boundary has Progress 4GL or OpenEdge applications.

## 1.1 Version

* Version: 1.0.0
* Date: 21 Sep 2016
* Key notes: Base Version

## 1.2 Use cases

* Technology: Progress
* Techno type: 4GL
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives list of CAST AIP configuration where Extension has been implemented: 

* CAST AIP release: 7.3.x Where X>=7.3.6
* Has previously worked for: Yes
* In version of Extension: Current (1.0.0 base version)

---
* CAST AIP release: 8.x
* Has previously worked for: Yes
* In version of Extension: Current (1.0.0 base version)

---

* CAST AIP release: Quality Rules
* Has previously worked for: Yes
* In version of Extension: Current (1.0.0 base version)

## 2.2 Other technology compatibility
No additional information available

## 2.3 Recent implementation 

* Date: Sept 21 2016
* CAST version: 8.1.0
* Extension version: 1.0.0
* Key notes: None
 
# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:

* An installation of any compatible release of CAST AIP (see table above)
 
## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to use

## 4.1 Features and Environment
Package and deliver your application (that includes source code which uses Progress 4GL or OpenEdge in the exact same way as you do for other extensions. Once the extension is installed, no further configuration changes are required before you can package your source code. Analyze your delivered application Progress 4GL or OpenEdge source code in the CAST Management Studio by creating a user defined UA job by Selecting Progress from the technology list. 

## 4.2 Analysis Strategy
To analyze Progress 4GL or OpenEdge files Create a user defined UA job by Selecting Progress from the technology list. 

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

The source code for Progress need to be delivered with the following file extensions

| Source Type   | Required Extension|  Mandatory/Optional |  Fourth Header  |
| ------------- | ----------------- |  ------------------ | -------------   |
| Program Files |        *.p        |
| Program Files |         *.w       |
| Content Cell  | Content     Cell  |



Program files                     *.p
           



  