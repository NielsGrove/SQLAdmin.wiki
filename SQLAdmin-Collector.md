The SQLAdmin Collector node has the collection of SQL Server information in the domain.
These collections has Collector scheduels that are with the local SQLAdmin Collector.
The SQLAdmin Collector collects SQL Server information on all components in the technology stack. 
* Database Engine
* Integration Services
* Analysis Services
* Master Data Services
* Data Quality Services
* Reporting Services

The current prototype of the SQLAdmin Collector is scripted in PowerShell, but to comply with the Fast principle in the [[Service Strategy]] the implementation should be in a more predictable way like C++.