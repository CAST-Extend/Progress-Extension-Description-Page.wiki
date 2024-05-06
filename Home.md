Welcome to the **Progress OpenEdge ABL** extension description page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "Progress OpenEdge ABL Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# Table of content
- [Introduction](#introduction)
- [Release Notes](#rn)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [OpenEdge ABL versions compatibility](#oecompatibility)
- [Qualification Process](#qualification)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Progress OpenEdge metamodel diagram](#diagram)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)


<a name="introduction"></a>
# Introduction 
This extension analyzes **Progress 4GL** aka **OpenEdge ABL** applications.  

<a name="situation"></a>
# In what situation should you install this extension?
The extension should be used in the following situations:   
The application boundary has Progress 4GL / OpenEdge ABL source code, but no or only very few OOABL code (see limitation below).   

## 1.1 Versions

## Version 2.2.6 Release Notes  

## Version 2.3.0 Release Notes
* Prolint results integration (+97 quality rules), when a PROLINT_CSV\a_prolint_results.csv file is delivered.
* call links in end_application (restored, after loss in v2.2.6)
* .pck fixes
* Fixes in ProgressScope definition : repair the contextual param. not transfered in Assessment Model.
* Fixes in Metric Tree (original Progress custom rules)
* Fixes for Volume diags : VOL001 and LOC001   

## Version 2.4.0 Release Notes
* Prolint integration - exception handling (file not found in KB, rule not found in metamodel,...)
* Prolint integration - Bookmark fixed (recomputed for processor tags)
* Prolint integration - multiple CSV file support
* Prolint integration - automatic relocation of file path (from Prolint execution folder to AIP Deploy folder)  

## Version 2.4.1 Release Notes
* Prolint integration - this release is a **quick fix** to use instead of 2.4.0 **when CSV delimiter is tab** (2.4.0 uses semicolon as hard-coded delimiter). A future version shall implement multiple delimiters (a choice of delimiters).  

## Version 2.4.2 Release Notes
* Upgrade to cast_upgrade_1_5_20
* Prolint integration - this release is a **quick fix** to use instead of 2.4.0 **when CSV delimiter is tab and CSV file contains relative path**   
* Prolint integration - exception management in case of invalid character in CSV file (UnicodeEncodeError)     
* Prolint integration - enhanced matching in case of mixed Unix and Windows filenames. '/' is now normalized to '\\'.  

## Version 2.4.3 Release Notes
* Prolint integration - fix issue with csv.Sniffer : not used anymore.
* Prolint integration - this release is a **quick fix** to use instead of 2.4.0 **when CSV delimiter is tab and CSV file contains relative path**  

## Version 2.4.5 Release Notes
* removed all clause ALTER FUNCTION  my_function (integer, integer, integer, integer) OWNER TO "operator";   in order to allow usage on CSS installation where admin is not 'operator', since this is a new feature in [RN 8.3.12](https://doc.castsoftware.com/display/DOC83/Changes+or+new+features+-+8.3.12).    
* Prolint integration : automatic detection of CSV dialect thanks to csv.Sniffer    

## Version 2.4.6 Release Notes
* Removed the extraneous license file.   
* Fixed the Master Files : IMPLQualityRules.xml is now provided, it was missing in previous releases.   
* For QRs 2400560 and 2400562, set diagnosisValueType="no-value" (instead of integer), because no associated value is computed.  Dashboard won't display the associated value anymore (it was always 1) for those 2 QRs.   

## Version 2.4.7 Release Notes
* ProgressStartProgram added in ProgressInformationTracking.xml for a PoC , as all .p source files are identified as such in case of re-analysis in same version (preprocessing in double).    
* Fix Comment definition in ProgressInformationTracking.xml, to avoid Warning message "end of comment XXX not found", "File skipped".    
* Fix ProgressBuffer definition in ProgressInformationTracking.xml, to detect all Buffer declarations.   
* Moved plugin.nuspec dependancy to AIP 8.3.0, to allow Assessment Model automatic update at installation. 
* SEVERE LIMITATION : the second package, PROLINT_CSV is required. Also, need to uncomment line 220 in Prolint3rdPartyIntegration.py. 

## Version 2.4.8 Release Notes (INTERNAL release)
* Fix of above SEVERE LIMITATIONS... WIP
* WARNING: Second DMT package is still required. Failure will lead to end_application Traceback, so no processing   

## Version 2.4.9 Release Notes (INTERNAL release)
* Restrict referLink (from Program/Function/Procedure/Include to Buffer) to the source_file   

## Version 2.4.10 Release Notes (INTERNAL release)
* Replace wrong staticLink with matchLink for Buffer FOR Table syntax   

## Version 2.4.10 Release Notes (INTERNAL release)
* More fixes in LanguagePattern   

## Version 2.4.11 Release Notes (INTERNAL release)
* Complete overhaul of C/S links : referXXX links for source file scope, and useXXX links for Database access.

## Version 2.4.12 Release Notes
* New identification for Program, Procedure and Function name : no '.' in the name. This fix the callee for several callLink, callProgLink, ...
* Enhanced identification of Progress Frame  

## Version 2.4.13 Release Notes
* Restrict referLink from ProgressControlTrigger, in addition the Program/Function/Procedure/Include) to ProgressBuffer to the source_file scope   
* Fix prototypeLink regexp, making it case-insensitive and valid for IN FRAME and WITH FRAME statements.   
* Restrict prototypeLink  for the 5 types CallerLinkable.   

## Version 2.4.14 Release Notes
* An object is created for CLS file
* Link is created between Namespace in CLS file and .Net namespace object.   
* Link is created between Proxygen file and Progress/.net class.  


<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)| 

# Compatibility

<a name="oecompatibility"></a>
## Progress OpenEdge versions compatibility

| Progress Version   | Supported   | Comment             |
| -------------      | ----------- |  ------------------ |
| V8                 | Yes         | To be confirmed     |
| V9                 | Yes         | S.../C... : version V9.1D with patch sp8,<br>C......./A.. BRAZIL : version v9.0B (TBC, see .r with c:\DLC90B\gui\..)   |
| V9.1D              | Yes*      | Starting from this release, application may use ABL (Advanced Business Language) in addition to legacy file types and syntax. See below qualification questions   |
| OpenEdge 10.1x      | Yes*   |                                      |
| OpenEdge 10.2B   | Yes*      | OpenEdge 10.2B used at A... Labs + In use at B... |
| OpenEdge 11.x   | Yes*        | not tested yet   |
| OpenEdge 11.5   | Yes*        | OpenEdge 11.5 in use at A... Labs (Q4 2016)   |
| OpenEdge 11.6   | Yes*        | not tested yet   |
| OpenEdge 11.7   | Yes         | OpenEdge 11.7 in use at I.. Lu..... (Q4 2022)   |
| OpenEdge 12.0   | Yes*        | not tested yet   |
| OpenEdge 12.1   | Yes*        | not tested yet. GA on August 2019   |
| OpenEdge 12.2 (LTS)   | Yes*  | not tested yet   |
| OpenEdge 12.3   | Yes*        | not tested yet. [GA on Oct, 2020](https://progress-be-prod.zoominsoftware.io/bundle/openedge-whats-new/page/Whats-New-in-OpenEdge-12.3.html) |
| OpenEdge 12.4   | Yes*        | not tested yet. [GA on July 29, 2021](https://community.progress.com/s/article/What-s-New-in-OpenEdge-12-4) |
| OpenEdge 12.5   | Yes*        | not tested yet. [GA on Feb 2022](https://docs.progress.com/fr-FR/bundle/openedge-whats-new/page/Whats-New-in-OpenEdge-12.5.html) |

Yes * : means legacy source code (Progress 4GL) is supported, but new OOABL files (classes) are not supported : you can go for a partial analysis (ignoring the .cls source code) if this makes sense in the specific context.  

Full list of versions at http://www.oehive.org/VersionHistory        
+ https://en.wikipedia.org/wiki/OpenEdge_Advanced_Business_Language#History

<a name="qualification"></a>
## Qualification process
The language version alone is not sufficient to qualify an application for this extension, due to limitation on new syntax.
The below list of checks and tests helps assess the gaps between an application and this extension capabilities.

| item   | Question                                       | Comment                     |
| -------|----------------------------------------------- |---------------------------- |
| #1     | version of Progress 4GL / OpenEdge ABL         | check if the version has been encountered already (using above "Language versions compatibility" table) |
| #2     | available file extensions                      | compare with Source Code Delivery Instruction table above, and detect gaps : list the file types that current UA profile does not manage (unless they can be mapped to an existing extension). For instance availability of Compiler XREF report in .xrf file format (instead of new .xml.xref format)  |
| #3     | usage of unsupported features - PP             | &IF, &THEN, &ELSEIF, &ELSE and &ENDIF preprocessor directive : for inclusion of blocks of code to compile                                                |
| #4     | usage of new unsupported features              | Since v9.1D, Progress introduced the following noticeable changes, that may affect the ability to analyse with current version of the extension (as of v2.4.5).  |  
|  | 2005 - 10.1A                   | OOABL, Events in batch mode, ProDataSet read/write xml   | 
|  | 2007 - 10.1B                   | double colon notation, Indeterminate arrays, XML xref, OOABL strongly typed events, OOABL overloading  |  
|  | 2008 - 10.1C                   | throw/catch/finally.   | 
|  | 2008 - 10.2A                   | ABL GUI for .NET, Structured error handling, Stream, OOABL static members, OOABL interface properties, OOABL array support, XML read/write enhancements, ProDataSet WHERE-STRING  |
|  |2009 - 10.2B                    | OOABL abstract classes, OOABL reflection updates.    |
|  |2011 - 11.0                     | Table-scan, JSON built-in objects, Temp-table blocking from funVSTs, ProDataSet infer relations from XML, OOABL interface inheritance, OOABL dynamic property accessors   |  
|  |2013 - 11.3                     | REST and Mobile, block-level undo, throw, ABL single-run, dynamic access to built-ins    
|  |2014 - 11.5                     | PASOE (Pacific Application Server for OpenEdge)             |
| #5 | sharing current metamodel and language pattern | A SME could check the accuracy of the UA profile with the sources he knows without proceeding with an actual analysis           |
| #6     | sharing current metamodel and language pattern | For a quick test. Using UA Assistant on preprocessed source code is the best advice : allow to check for correct artifact detection, with side by side view on detected objects + links and source code                                                 |


<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3 to 8.3.48**, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK.

| CAST AIP Release | has previously worked  | in version of extension|
|:-------------------:|:---------:|:------:|
| 8.3.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | 2.2.6 to 2.4.14 | 
| 8.2.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | |
| 8.1.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | |  
| 8.0.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | | 
| 7.3.x | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | | 

<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 


## 2.3 Recent implementations 

| Date             | CAST version |  Extension version | Key notes     |
| ---------------- | ------------ |  ----------------- | ------------- |
| November 2017    | 8.1.0        | 1.0.0-funcrel      |  see BBA      |
| September 2016   | 8.1.0        | 2.2.6              |  see Dhiraj   |
| xxx 2017         | 8.2.5        | 2.2.6              |  see Shruthi  |
| January 2018     | 8.2.7        | 2.3.0              |  see Ali      |
| March 2018       | 8.3.2        | 2.4.0              |  see Arnaud   |
| May 2018         | 8.3.2        | 2.4.x              |  see Dhiraj   |
| Nov 2019         | 8.3.14       | 2.4.5              |  see Prabina  |
| Sept 2020        | 8.3.14       | 2.4.5              |  see Prabina  |
| November 2022    | 8.3.47,48    | 2.4.6,...13        |  see Kumar P. |
| April 2024    | 8.3.57    | 2.4.14       |  see Smitha |


<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  
Please note, this extension is NOT recognized by Console (as of 2.4.0-funcrel), the creation of an Analysis Unit must be performed manually.   

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions
 
## 3.2. Installation Instructions
* **Download** the extension from CAST Extension Downloader
* if you don't plan to use Prolint rules, then it is recommended to **switch** as follow:    
   **move** to folder C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.Progress.2.4.0\InstallScripts\Common\ADG    
   **rename** ADG_METRIC_TREE_UA_PROGRESS-NO-PROLINT.pc_ to ADG_METRIC_TREE_UA_PROGRESS-NO-PROLINT.pck    
   **rename** ADG_METRIC_TREE_UA_PROGRESS+PROLINT.pck to ADG_METRIC_TREE_UA_PROGRESS+PROLINT.pc_    
   it will install only the Progress quality rules, in order to avoid the Prolint rules.
* With Server Manager, **Manage Extension** and select the latest version of "**_Technology Extension for Progress OpenEdge ABL_**"
* For AIP 8.0.x to 8.2.x, **Edit** Dashboard Service and **Import Assessment Model** (from CENTRAL to MNGT schema)
** This last step is no more required with AIP 8.3+


# 4. How to use

## 4.1 Features and Environment
Package and deliver your application (that includes source code which uses Progress 4GL or OpenEdge in the exact same way as you do for other extensions. Once the extension is installed, no further configuration changes are required before you can package your source code. Analyze your delivered application Progress 4GL or OpenEdge source code in the CAST Management Studio by creating a user defined UA job by Selecting Progress from the technology list. 

## 4.2 Analysis Strategy
To analyze Progress 4GL or OpenEdge files, you must **create** a user defined UA analysis unit by **selecting** Progress from the technology list.    
In case of Prolint results integration, **a second DMT package need to be created**, by the name **PROLINT_CSV**. This name is mandatory. It must contain all .csv files (files extension is required).

## 4.3 Extension of Technology Coverage, with UA/UI
The source code for Progress OpenEdge ABL need to be delivered with the following file extensions:

| Source Type   | Required Extension|  Mandatory/Optional |  Comment                                                   |
| ------------- | ----------------- |  ------------------ | ---------------------------------------------------------- |
| Program Files | *.p               |                     |.P is for batch programs                                    |
| Program Files | *.w               |                     |.w is for GUI programs                                      |
| Program Files | *.dp              |                     |.dp is for Designer Program                                 |
| Program Files | *.r               |  Optional           |.r is the object code                                       |
| Program Files | *.x               |                     |.x is wanted for each .dp file                              |
| Frame/Forms Files| *.f            | Not supported       |.f is an include file for Frame or Form layout - Not yet supported (as of v2.4.x) |
| Class Files   | *.cls             | Partially supported       | CLS object, ABLNetNameSpace,ABLInterface                  |
| Compiler XREF report | *.xref     |                     | 1 .xref per .p .w and .dp program. Used to draw additional link. Note : .xref.xml (available since 10.1B) are not managed |
| Database Files| *.df              |                     | 1 .df file per schema                                      |
| Trigger Files | *.t               | Not supported       |schema trigger definition : TRIGGER PROCEDURE for ASSIGN|WRITE|DELETE ...|
| StartUp procedures files          | *.su   | Optional   |   |
| Include Files                     | *.i    |            |   |
| Include Files                     | *.ic   |            |   |
| Include Files                     | *.inc  |            |   | 
| Include Files                     | *.i4   |            |   |
| Include Files                     | *.im   |            |   |
| Include Files                     | *.in1  |            |   |
| Global Variables                  | *.var  | Optional   |   |
| Proxygen File | *.xpxg              |                     |                                  |

**Note** : unlisted and unsupported file extensions will be ignored. A proper check need to be performed for each initial onboarding. If needed, and if applicable (same nature/syntax), an automated renaming of should be performed (in order to take into account content of files with unlisted extension, thanks to renaming to a supported extension). 

### Pre-processors for UAs/UIs
Preprocessing of source code is automated i.e. it is launched automatically before analysis.


## Source preparation and analysis configuration instructions
        
Progress source files will be analyzed where they live.

## Prolint fullpath relocation configuration
v2.4.0 introduce the automated relocation. However, this must be configured, thanks to **ProgressProlint.cfg** file available at root of the extension.
Once set to your specific Prolint and AIP analysis paths, the extension will replace the folder path on the fly, to allow matching.    
When the configuration is not correct, 100% of the files will be rejected and you will find Warning message in the body of ApplicationExtensions-20180314-102706.castlog, as well at the end of the log.

## Analysis processing

Analysis will be conducted as follow:       
* The **UA engine** will run on the selected source code, and save Progress objects in the Analysis Service.
  * This task produces a log file, for instance in 8.3.2 UA_PG_35140-20180314-102709.castlog, accessible from CMS GUI, and important to check.
* An **application level** extension will perform several tasks : dynamic links creation, Prolint results integration.
  * This task produces a log file, for instance in 8.3.2 ApplicationExtensions-20180314-102706.castlog, accessible from CMS GUI, and important to check.        
* At **snapshot time**, the framework will compute Progress quality rules for these object types.       
  * This task writes records in mytriplet_local.**dss_history** table, important to check in case of issue.       

## Checks to be performed upon analysis - Prolint integration option
By default the extension will search for .csv files in PROLINT_CSV folder.
The application level extension will generate a log at following location:    
    &lt;LISA folder&gt;\\&lt;application_id&gt;\\ApplicationExtensions.castlog   (8.2.x)    
    &lt;Log folder&gt;\\&lt;application_name&gt;\\&lt;Take_a_snapshot_of_xxx&gt;\\ApplicationExtensions-20180314-102706.castlog (8.3.x)

The checks to perform are following:
* Presence of Warnings along the log. These exceptions are also reported again at end of log as follow:
########### Final report on rules not found in metamodel ###########
INFO:root:MetaModel not in synch : property not found : Prolint_CustomMetrics.noundo9
INFO:root:########### Final report on files not found in KB ###########
INFO:root:File not found in KB (is it analyzed at all ?) : D:\CASTMS\Deploy_827\APP4\PG_UA\src\arc\serveur\not_analyzed001.p
INFO:root:File not found in KB (is it analyzed at all ?) : D:\CASTMS\Deploy_827\APP4\PG_UA\src\cnx\triggers\aact010.t
* Nb of rows processed : last message: Number of rows found in CSV file : 10

If needed, you can run the analysis in Debug mode, in order to have more log message. This is available with **Run Analysis only**.

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

Following Warning messages is harmful in some case: you should investigate them 
> Warning	MODULMSG ; Job execution	Extension com.castsoftware.uc.progress has encountered an issue : 
Internal problem.

Following Warning messages are harmful in some case: you should investigate them         
> Warning	MODULMSG ; Job execution	end of string ''' not found        
> Warning	MODULMSG ; Job execution	File skipped : D:\CASTMS\Deploy_826\APP1\PG\some progress source file.p

* Check Analysis Unit content
  * Check at least that the number of *Files which contain source code* is equal with the DMT package content (total number of files matching the Progress files extensions)
  * Check that you have a decent number of Progress Programs, match sum of .p and .w files analyzed.
In case of mismatch, there is likely a parsing error.
    
Sample AU content (accessible from CAST MS, Edit Analysis Unit, tab Execute):

![Sample AU content with all object types](https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/Screenshot%202024-05-06%20111316.jpg)

<a name="expect"></a>
# What results can you expect?
Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
The analysis produce objects and links in the analysis service.
In addition, quality rules are computed and visible in CAST Dashboards.

<a name="objects"></a>
## List of custom objects

| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2400004     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressProgram.ico" alt="Program" width="32" height="32">   | Progress Program     |
| 2400005     | <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressProcedure.ico" alt="Procedure" width="32" height="32">   | Progress Procedure    |
| 2400006     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressFunction.ico" alt="Function" width="32" height="32">   | Progress Function     |
| 2400007     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressWorkTable.ico" alt="WorkTable" width="32" height="32">   | Progress Work Table    |
| 2400009     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressGlobalVariable.ico" alt="GlobalVariable" width="32" height="32">   | Progress Global Variable     |
| 2400011     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressIncludeFile.ico" alt="IncludeFile" width="32" height="32">   | Progress Include File  |
| 2400012     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressTempTable.ico" alt="TempTable" width="32" height="32">   | Progress Temp Table    |
| 2400013     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressDesignerProgram.ICO" alt="DesignerProgram" width="32" height="32">   | Progress Designer Program  |
| 2400016     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressBuffer.ICO" alt="Buffer" width="32" height="32">   | Progress Buffer    |
| 2400010     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressDatabaseTable.ICO" alt="DatabaseTable" width="32" height="32">   | Progress Database Table  |
| 2400021     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressDatabaseTableField.ICO" alt="DatabaseTableField" width="32" height="32">   | Progress Database Table Field    |
| 2400022     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressDatabaseTableIndex.ICO" alt="DatabaseTableIndex" width="32" height="32">   | Progress Database Table Index  |
| 2400030     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressFrame.ICO" alt="Frame" width="32" height="32">   | Progress Frame    |
| 2400031     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressControlTrigger.ICO" alt="Trigger" width="32" height="32">   | Progress Control Trigger  |
| 2400040     |  <img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ProgressStartProgram.ICO" alt="StartupProgram" width="32" height="32">   | Progress Startup Program    |
|2400041|<img src="https://github.com/CAST-Extend/Progress-Extension-Description-Page/blob/master/ProgressProxygenFile.ico" alt="ProgressProxygenFile" width="32" height="32">   |ProgressProxygenFile|
|2400042|<img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/CalltoProgressProcedure.ico" alt="CalltoProgressProcedure" width="32" height="32">   |CalltoProgressProcedure|
|2400043|<img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ABLClass.ICO" alt="ABLClass" width="32" height="32">   |ABLClass|
|2400044|<img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ABLNetNameSpace.ICO" alt="ABLNetNameSpace" width="32" height="32">   |ABLNetNameSpace|
|2400045|<img src="https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/ABLInterface.ICO" alt="ABLInterface" width="32" height="32">   |ABLInterface|



<a name="links"></a>
## 5.3 Links

![](https://raw.githubusercontent.com/CAST-Extend/Progress-Extension-Description-Page/master/Screenshot%202024-05-06%20115537.jpg)


<Visio image TOBE DESIGNED and then ADDED>

<a name="rules"></a>
## 5.4 Quality Rules

<a name="rulespertc"></a>
### List of quality rules - per technical criteria

| 61001       | Architecture - Multi-Layers and Data Access                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400120     | Progress: Avoid External Procedures with a high Fan-out                                       |
| 2400122     | Progress: Avoid Internal Procedures with a high Fan-out                                       |
| 2400124     | Progress: Avoid Functions with a high Fan-out                                                 |
| 2400126     | Progress: Avoid External Procedures with a high Fan-in                                        |
| 2400128     | Progress: Avoid Internal Procedures with a high Fan-in                                        |
| 2400130     | Progress: Avoid Functions with a high Fan-in                                                  |

| 66009       | Architecture - Reuse                                                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400160     | Avoid Too Many Copy Pasted Artifacts (Progress custom params)                                 |

| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400180     | Progress: Avoid External Procedures with High Cyclomatic Complexity                           |
| 2400182     | Progress: Avoid Internal Procedures with High Cyclomatic Complexity                           |
| 2400184     | Progress: Avoid Functions with High Cyclomatic Complexity                                     |

| 61027       | Dead code (static)                                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400320     | Progress: Avoid unreferenced External Procedures                                              |
| 2400322     | Progress: Avoid unreferenced Internal Procedures                                              |
| 2400324     | Progress: Avoid unreferenced Functions                                                        |
| 2400326     | Progress: Avoid unreferenced Tables                                                           |

| 61028       | Documentation - Volume of Comments                                                            | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400530     | Progress: Avoid undocumented External Procedures                                              |
| 2400532     | Progress: Avoid undocumented Internal Procedures                                              |
| 2400534     | Progress: Avoid undocumented Functions                                                        |
| 2400536     | Progress: Avoid External Procedures with a low comment/code ratio                             |
| 2400538     | Progress: Avoid Internal Procedures with a low comment/code ratio                             |
| 2400540     | Progress: Avoid Functions with a low comment/code ratio                                       |

| 61019       | Efficiency - SQL and Data Handling Performance                                                | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400560     | Progress: Avoid tables not having at an index                                                 |
| 2400562     | Progress: Avoid Temp Table without no-undo statement                                          |

| 61022       | Volume - Number of Components                                                                 | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400860     | Progress: Avoid External procedures with too many internal procedures                         |

| 61023       | Volume - Number of LOC                                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2400880     | Progress: Avoid large External Procedures - too many Lines of Code                            |
| 2400882     | Progress: Avoid large Internal Procedures - too many Lines of Code                            |
| 2400884     | Progress: Avoid large Functions - too many Lines of Code                                      |

List of **Prolint quality rules** is available in the form of Master Files, in tool extension [com.castsoftware.labs.3rdparty.csv.integration](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.3rdparty.csv.integration/), folder \generators\output. 
    
It is generated by generators.generatesMetamodelAndMasterFilesFromProlintCSV.py
It is now also available in com.castsoftware.uc.progress\MasterFiles\ folder, part of Technology Extension for Progress OpenEdge ABL extension.   

<a name="limitations"></a>
# 6. Known Limitations

## 6.1 Limitations
* **OOABL** is partially supported.  
* Preprocessor adds tags at each run analysis on same application version : **only `Add version` action is supported**  
* LoC metric is affected in case of .xref analysis (counted as regular code inside the .p, .w and .i source files)  
* **Preprocessor directives** are not supported.
     This includes : [&IF, &THEN, &ELSEIF, &ELSE, and &ENDIF preprocessor directives](https://documentation.progress.com/output/ua/OpenEdge_latest/index.html#page/dvref%2F-if%2C--then%2C--elseif%2C--else%2C-and--endif-preproces.html%23)
                     [&SCOPED-DEFINE preprocessor directive](https://documentation.progress.com/output/ua/OpenEdge_latest/index.html#page/dvref%2F-scoped-define-preprocessor-directive.html%23)
* **Statement directives** not supported.
    For instance, &ANALYZE-SUSPEND and &ANALYZE-RESUME statement directives are not supported. See 
    As a consequence, alternative Progress Functions could be analyzed twice instead of once only.
* Client/Server Links : as other UA Languages, our engine is not able to differentiate some links to Tables or Views. You must be aware that Progress OpenEdge analysis can include some false links to Progress Tables and Views.
* Dead Code : Progress Applications are usually often used by batches. If you notice some java .jar archives or shell scripts (*.sh; *.ksh), make sure you create an according job in order to create those files in your KB and complete missing links with a Reference Finder.
* Poor quality model (only 24 quality rules, only 2 specific rules). Could be enhanced with Prolint results integration.
* In case of .csv file with no header, the following error will be raised :    
WARNING:root:plugin has encountered the following error : Traceback (most recent call last):    
  File "...Extensions\com.castsoftware.uc.progress\lib_cast_upgrade_1_5_20.zip\lib_cast_upgrade_1_5_20\internal\find_plugins.py", line 66, in call_application_level_extensions    
parameter)
  File "D:\Program Files\CAST\8.3\ThirdParty\Python34\lib\site-packages\cast\__init__.py", line 95, in _call_extension2
    method(parameter)    
  File "D:\SOURCES\DEV\com.castsoftware.uc.progress\Prolint3rdPartyIntegration.py", line 91, in end_application
    logging.debug (str(row['rule']) + ' at line ' + str(row['linenumber']) + ' of file ' + str(row['sourcefile']))   # UnicodeDecodeError: 'utf-8' codec can't decode byte 0xe0 in position 1512: invalid continuation byte     
**KeyError: 'rule'**      --> solution : provide a .csv file with headers (a line with the column names)     

## 6.2 Possible evolutions
* Prolint rules integration (80-100 quality rules, computed by Prolint, to be integrated automatically from .csv files to AIP) thanks to the tooling [Tooling for third party analyzer integration](https://github.com/CAST-Extend/com.castsoftware.labs.3rdparty.csv.integration/wiki) --> **DONE in v2.3.0**
* Have the scope of Prolint quality rules zeroed automatically if no .csv is provided (no Prolint results files).    
     in V2.4.0 you have to switch the .pck delivered to InstallScripts\Common\ADG\ADG_METRIC_TREE_UA_PROGRESS-NO-PROLINT.pc_  (rename thus guy to .pck, and rename the other one to .pc_).
* Move existing preprocessor and LanguagePattern to SDK-based parsing.
* Move existing rules from MAv2 to SDK-based quality rules.
* Add support of *.t files (schema trigger definition : TRIGGER PROCEDURE for ASSIGN|WRITE|DELETE ...)
* Determine automatically which character is the delimiter for Prolint CSV files. (it is hard-coded for now).
* Add support of *.f files, a kind of include file   
* Add support for Form declaration, see https://docs.progress.com/ru-RU/bundle/openedge-database-tools-117/page/FORM-Statement-option.html   
* Get rid of the 2nd DMT package requirement: in the case of no .CSV, we want to avoid to create this package.    
* Support REST and SOAP services calls   

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* ProgressMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* ProgressLanguagePattern.xml : This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags
* ProgressCastMetrics.xml : This file is used to define custom grep based metrics using regular expressions.
* ProgressInformationTracking.xml : This file is used to reduce the number of incorrect links that may be detected when you run the CAST Universal Analyzer on your newly defined language. i.e. it allows you to refine the link search scope
* InstallScripts Folder : This folder contains the custom Metric Tree and PL/pgSQL functions for the quality rules

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.  