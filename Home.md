Welcome to the com.castsoftware.labs.pl1.to.db2 wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension provides automated configuration for PLI to DB2 link creation.

<a name="situation"></a>
# In what situation should you install this extension?
When your Mainframe application contains PL/1 programs accessing DB2 for z/OS database.
The following pattern is supported:    
- PL1 DCLGEN are delivered, and SQL Analyzer is used to analyse the DDL.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.11 and 8.3.4, and will be also in future versions.
It relies on Extension SDK.    
Furthermore, it has been tested with:    
- PLI Analyzer v1.0.5    - however, DCLGEN files must preprocessed by PLI Analyzer v1.0.2 or lower.
- SQL Analyzer v2.3.2    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
 
Perform a normal SQL Analyzer analysis for the SQL part.    
Perform a normal PL/1 analysis (Product extension) for the PL/1 part.    
Make sure DCLGEN copies are delivered: Get DCLGEN generated from IBM DB2® Interactive (DB2I) Defaults Panel 1 as follow :     
[How to Select Language During Creating DCLGEN](https://srinimf.com/2016/11/03/how-to-select-language-during-creating-dclgen/)    
or    
[DB2I Defaults Panel 1 (IBM DB2 10 for z/OS)  ](https://www.ibm.com/support/knowledgecenter/en/SSEPEK_10.0.0/apsg/src/tpc/db2z_db2defaultspanel1.html)      
This generates one file per table.    

Preprocess the DCLGEN as follow:    
**copy** files in C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.pl1.1.0.2\\**TOOLS\PL1_Pre-Processor\input**, and **run** launch.bat.     
**deliver** and **analyze** the files generated in **output** folder.     


<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (PL1 Universal Analyzer + SQL Analyzer) + any other analysis unit, the Extension point End Application is launched.     
There, the com.castsoftware.labs.pl1.to.db2 extension will link PLC DB2 Table and SQL Analyzer Table / View objects of same name.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
PLI analyzer log : responsible to create the PLC DB2 table objects     
SQL Analyzer : responsible to create the Table and View objects      
Application Extension log : responsible to create the links. This log is stored in LISA folder.

In order to check for presence of PLC DB2 Table objects, view Analysis Unit Content for PLI Analysis Unit.    
When DCLGEN have been delivered , preprocessed and analyzed correctly, the result should be as follow:     

![PLC DB2 Table](https://github.com/CAST-Extend/com.castsoftware.labs.pl1.to.db2/blob/master/PL1_AU_content.png?raw=true)


In case of absence of PLC DB2 Table objects, following should be checked:     
DCLGEN files delivered at all ?    
DCLGEN files preprocesssed ? a proper begin tag BEGIN_PLC(TABLE123), and end tag END_PLC(TABLE123) should be present.     
DCLGEN files analyzed correctly ?     

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| matchlink        | PLC DB2 Table  | Table or View   |  Match link (X) is used since caller and callee are the same object  |

<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample graphical view](https://github.com/CAST-Extend/com.castsoftware.labs.pl1.to.db2/blob/master/GV_links.png?raw=true)

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- Pattern for no DCLGEN is not managed
- Pattern for DCLGEN but DB2 for z/OS Analyzer (till AIP 8.2.x) is not managed

<a name="RN"></a>
# Release Notes

## Version 2.1.0 Release Notes
* Initial version, cloned from com.castsoftware.labs.jcl.to.pl1

## Version 2.1.1 Release Notes
future version placeholder
