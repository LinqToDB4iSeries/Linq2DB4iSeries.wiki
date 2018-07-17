# V2.1.0 TBC
* Checked compatibility with Linq2Db v2.1.0
* Added ConnectionString parameters to specify MinVer and MapGuidAsString (see below)
* Improved ProviderDetector
* Removed Dependency upon specific version of IBM.Data.DB2.iSeries.dll [#14](https://github.com/LinqToDB4iSeries/Linq2DB4iSeries/issues/14)
* Fixed and refactored LoadExpressions [#13](https://github.com/LinqToDB4iSeries/Linq2DB4iSeries/issues/13)  

## Compatibility
This release is compatible with V2.0.0 - 2.1.0 of Linq2Db

## Connection String
The iSeries provider actually provides four providers to cater for the combinations of version (< 7.1 PTF 38 => ) and how Guids are mapped (version independent).  This has been activated by constructors parameters on the Provider or by config parameters.  This release has added a third way of specifying these by adding parameters to the Connection string.  This facilitates the Provider detector selecting the correct version based purely on the connection string.  If these options are specified differently then the ones specified in the connection string will be used if present.

MinVer=7_1_38, 7_2 or 7_3 will generate the SKIP/FETCH syntax introduced in V7.1 PTF 38

MapGuidAsString=true will generate Guids as strings rather than bit data

These extra parameters are removed **before** the connection string is applied to the iDataConnection so have no effect on the underlying connection object.

### Example 

Data Source=MYSERVER;User ID=LOGON;Password=PASSWORD;Library List=LINQ2DB73G;Default Collection=LINQ2DB73G;Naming=1;MinVer=7_1_38;MapGuidAsString=true



