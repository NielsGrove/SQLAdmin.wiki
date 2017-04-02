# (SQLAnchor)
The User Interface implemented in the client “SQLAnchor” is meant to run not only in normal circumstances but also in an emergency situation. Actually SQLAnchor should be useful to the stressed Database Administrator (DBA) in the near-ultimate emergency.

This gives that SQLAnchor should be able to run on a bare Windows installation – in a supported version – without further installations of other applications or frameworks. Think of the situation where the DBA office is gone with all notes and workstations and the Problem Manager has bought some home computers at the local Radio Shack. 

To be able to handle the situation where the central data is unavailable, SQLAnchor should have a persistent local data cache. These data must be maintained automated under normal circumstances.

Also SQLAnchor should be able to be executed in another security context than the local user, e.g. by runas.exe.

Data to and from SQLAnchor are handled by stored procedures in the schema “sqlanchor”. See also the description of [[SQLAdmin Inventory]].

## Functions
* Ping Computer
* Start PowerShell
* Start SQL Server PowerShell (SQLPS)
* Start the Management Console "Computer Management"
* Start Remote Desktop

## Technology Discussion
For now SQLAnchor is implemented by HTA (see below). The next major rewrite will most likely be Winforms in PowerShell. But I am also considering a gamification of SQLAnchor, redesign it and rewrite it using DirectX with C++.

### HTML Application (HTA)
| Pro | Contra |
|---|---|
| Is part of a default Windows installation for several versions of Microsoft Windows. | Can not be executed from a remote file share. A workaround is to copy the hta-file to the temp-folder, and execute is from here. |
| - | Looks like to be discontinued with WSH. |

A quick and simple solution, that works fine.

MSDN Library: [HTML Applications](http://msdn.microsoft.com/en-us/library/ms536471.aspx)