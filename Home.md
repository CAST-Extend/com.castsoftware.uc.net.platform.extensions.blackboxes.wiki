Welcome to the com.castsoftware.uc.net.platform.extensions.blackboxes wiki!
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
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file used for C/S link resolution inside the .NET analyzer.     
This must be used even when the Dataflow Analyzer is not enabled, since .NET Analyzer uses CASTIL for accurate C/S links resolution (dataflow mode).      

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses [.Net Platform Extensions](https://github.com/dotnet/extensions) to write to log files.    
This can be detected with both a reference to a NuGet package in .csproj file:   
`<PackageReference Include="Microsoft.Extensions.Logging" Version="3.2.0" />`  
or
`<PackageReference Include="Microsoft.Extensions.Logging.Abstractions" Version="2.2.0" />`  

and with the using clause in .cs code file :   
`using Microsoft.Extensions.Logging;`   

   
How can one notice such a configuration is required ?   
When a Microsoft.Extensions.Logging log method is listed in the SecurityAnalysis log in the paragraph `'Method without neither implementation nor definition for the current flaw search:'`:     
[Microsoft.Extensions.Logging.Abstractions]Microsoft.Extensions.Logging.LoggerExtensions.LogError([Microsoft.Extensions.Logging.Abstractions]Microsoft.Extensions.Logging.ILogger,[System.Runtime]System.String,[System.Runtime]System.Object[])    
[Microsoft.Extensions.Logging.Abstractions]Microsoft.Extensions.Logging.LoggerExtensions.LogError([Microsoft.Extensions.Logging.Abstractions]Microsoft.Extensions.Logging.ILogger,[System.Runtime]System.Exception,[System.Runtime]System.String,[System.Runtime]System.Object[])    
(and more...) 


It means the methods are external (no implementation = no .cs files) and no definition exist for the method's semantic.   
These log methods need a definition for the security analyzer to start a flaw search: this a Log.write type of method, writing a Log record.     

   

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |promoted in .Net Analyzer since V. |
| -------------------------|:-------------------------------- |:------------------------ |:--------------------------------- |
| .NET Platform Extensions | Microsoft.Extensions.Logging.LoggerExtensions      | not yet  |not yet                      |
| .NET Platform Extensions | Microsoft.Extensions.Logging.ILogger               | not yet  |not yet                      |


**Upside** (not yet supported) :  
| Library name             | namespace or class               | support                           |
| -------------------------|:-------------------------------- |:--------------------------------- |
| .NET Platform Extensions | Microsoft.Extensions.Logging      | not yet                          |
| .NET Platform Extensions | Microsoft.Extensions.Logging.Abstractions      | partial (v2.1.0)    |
| .NET Platform Extensions | Microsoft.Extensions.Logging.Configuration     | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.Console           | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.Debug             | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.EventLog          | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.EventSource       | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.Testing           | not yet             |
| .NET Platform Extensions | Microsoft.Extensions.Logging.TraceSource       | not yet             |


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)    
You should define all methods encountered in the dataflow search, unless they will stop the search.    

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`NET.platform.extensions.Logging.2.1.0`** (version will vary) has been loaded correctly as follow:              

2020-08-21 09:17:16,872 [1] INFO  Adding blackbox  C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.net.platform.extensions.blackboxes.2.1.0\configuration\blackboxes\NET.platform.extensions.Logging.blackbox.xml
2020-08-21 09:17:16,872 [1] INFO  Validating NET.platform.extensions.Logging.2.1.0  

Please note that the .Net Analyzer (as of 1.2.8-funcrel) still produces a WARN message for this loading (with DataflowRunner does not) :    
2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)   
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)     
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    	
 2020-08-21 09:14:44.668322	Warning	MODULMSG ; Job execution	A method overrides that existing method: [cast#lib]Log.write([cast#lib]!!0)    



2) Check that the search **!!!Process flaw 15 of 22: Log forging** has couple of entrypoints (the number of calls to logging target methods (info, warn, debug, fatal, verbose, ...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     (or very low number of targets) would be the sign that either the application does not use .Net Platform Extensions Logging directly, or that the blackbox did not apply correctly.    



<a name="expect"></a>
# What results can you expect?

Flaw searches for following QRs will be enabled for .NET applications using .Net Platform Extensions Nuget package.     
"Avoid Log forging vulnerabilities"     

Less unsure links submitted to ALV (Automatic Link Validator) and DLM (if ALV fails to ignore them, and thus skip them) thanks to the `NoLink` param (LogForging target is the same as NoLink param).
       

Starting from these newly defined targets, the searches will try to resolve the parameters and eventually find a tainted input.      

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than logging should be defined as collection, in order to favor DF engine not to stop on undefined methods (DF inside .NET Analyzer does not use on-the-fly algo).    
-  define additional methods (see comments in blackbox file)
   

## Release Notes

## Version 2.1.0 Release Notes
* Initial publication, after private test on first application
* Defines 4 target methods for Log Forging

## Version 2.2.0 Release Notes
* Add 1 target method for Log Forging, for ILogger interface.

## Version 2.3.0 Release Notes
* future release, based on feedback of previous ones