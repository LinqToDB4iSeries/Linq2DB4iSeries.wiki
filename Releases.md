# Release Numbering
The release number will follow the release number of Linq2DB that this package is compatible with.  The revision wil be specific to this package.
e.g. release 2.2.0.1 release is compatible with Linq2Db 2.2.0.

# V6.6.0 15/12/2026
- Compatibility with linq2db V6.6.0
- Fixed provider specific bulk copy falling back to multiple rows on unused data connections.
- Optimized parameter and Null casting to avoid unnessecary casts.
- Optimized sql generation for cast operations.
- Improved test coverage
- Support for LinqToDB.Identity

# V6.5.1 6/11/2026
- Upgraded to linq2db 6.5.1
- Included missing Serial.runsettings
- Added AGENTS file and skill for linq2db upgrade preparation
- Localized and optimized Boolean expressions and coalesce tests for DB2iSeries
- Enhanced DB2iSeriesSqlOptimizer to handle OleDb decimal overflow and add unit test for wide decimal union operations
- Added mapping for string.PadRight functionality in DB2iSeriesLoadExpressions
- Added date shifting functionality in DB2iSeriesSqlExpressionConvertVisitor.cs;
- Added validation for bulk copy operations to ensure at least one column is present for inserts.
- Updated DateTime conversion logic to handle SQL literals more effectively.
- Added appropriate casts for Timestamp literals in SQL to retain time semantics when comapring with Date columns.
- Improved support for DateTimeOffset in DB2iSeries mapping schema and tests
- Introduced decimal parsing functionality in SqlNumberParser.
- Fixed regression issue with Guid as String
- Add OleDbNumericReader to handle DBTYPE_NUMERIC values for OleDb
- Enhance DB2iSeriesSqlBuilder to handle temporary table options

# V6.5.0 13/10/2026
- Upgraded to linq2db v6.5.0

# V6.3.0 14/6/2026
- Upgraded to linq2db v6.3.0

# V6.2.1 25/4/2026
- Upgraded to linq2db v6.2.1
- Improved SQL generation by enabling some copatibility flags. The following flags where enabled:
   - IsCrossJoinSupported
   - IsDistinctFromSupported
   - CalculateSupportedCorrelatedLevelWithAggregateQueries (with SupportedCorrelatedSubqueriesLevel = 1)
   - IsUnionAllOrderBySupported
   - IsOrderByAggregateSubquerySupported

# V6.1.0 15/12/2025
* Updated for compatibility with Linq2Db v6.1.0

# V6.0.0 13/12/2025
* Updated for compatibility with Linq2Db v6.0.0
* Improvemens to WHERE EXISTS clauses
* Added OverridingSystemValue hint
* Fixed an issue with DB2 stored procedure calls
* Addded connection string sanitization ability
* Improved setup API

# V5.4.0 26/3/2024
* Updated for compatibility with Linq2Db v5.4.1

# V5.1.1 2/4/2023
* Updated for compatibility with Linq2Db v5.1.1

# V5.1.0 22/3/2023
* Updated for compatibility with Linq2Db v5.1.0
* Properly supported new DataOptions configuration
* Supported DateOnly

# V5.0.0 24/2/2023
* Updated for compatibility with Linq2Db v5.0.0

# V4.4.1 6/2/2023
* Updated for compatibility with Linq2Db v4.4.1

# V4.3.0 6/10/2022
* Updated for compatibility with Linq2Db v4.3.0

# V4.2.0 22/9/2022
* Updated for compatibility with Linq2Db v4.2.0
* Improved performance of AttributeMetadataReader

# V4.0.1.1 18/9/2022
* Fixed an issue with ODBC stored procedure calls

# V4.0.1 1/6/2022
* Updated for compatibility with Linq2Db v4.0.1

# V3.7.0 29/5/2022
* Updated for compatibility with Linq2Db v3.7.0

# V3.6.0 9/12/2021
* Updated for compatibility with Linq2Db v3.6.0
* Added SourceLink support

# V3.3.0 19/11/2021
* Updated for compatibility with Linq2Db v3.3.0

# V3.1.6.1 10/1/2021
* Fixed optimizer always reverting to ROW_NUMBER instead of LIMIT/OFFSET

# V3.1.6.0 21/11/2020
* Added proper cast to NULL SqlValues
* Added IMMEDIATE to truncate table clause
* Handled table name when schema missing properly
* Handled procedure schema calls for each provider
* Fixed a bug where Data_Type was not retreived in procedure parameters
* Removed all references to AccessClient .net provider from .net Standard build
* Fixed Week function using iSeries embedded Week function instead of DayOfYear/7
* Merge and NChar support in provider flags
* Ported all tests from linq2db v3.1.6

# V3.1.5.0 22/10/2020
* Checked for compatibility with Linq2Db v3.1.5
* Added support for .net Standard 2.0
* Added support for OleDb, ODBC and DB2(DB2Connect) providers
* Added AccessClient native .net provider provider specific bulk copy
* Many compatibility fixes and improvements.

# V2.9.2.0 03/09/2019
* Updated for compatibility with Linq2Db v2.9.2

# V2.9.0.0 03/09/2019
* Updated for compatibility with Linq2Db v2.9.0

# V2.7.0.0 03/05/2019
* Updated for compatibility with Linq2Db v2.7.0

# V2.6.1.0 27/12/2018
* Updated for compatibility with Linq2Db v2.6.1
* changed Licence tag in NuSpec 
* Added DBProviderFactory support ([#29](https://github.com/LinqToDB4iSeries/Linq2DB4iSeries/issues/29))

# V2.6.0.0 15/12/2018
* Modifications for compatibility with Linq2Db v2.6.0

# V2.5.0.0 02/11/2018
* Updated compatibility with Linq2Db v2.5.0

# V2.4.0.0 10/10/2018
* Updated compatibility with Linq2Db v2.4.0

# V2.2.0.3 10/08/2018
* Updated compatibility with Linq2Db v2.2.0
* Improved ProviderDetector which will check which version of the iSeries it is running against.
* Removed Dependency upon specific version of IBM.Data.DB2.iSeries.dll [#14](https://github.com/LinqToDB4iSeries/Linq2DB4iSeries/issues/14)
* Fixed and refactored LoadExpressions [#13](https://github.com/LinqToDB4iSeries/Linq2DB4iSeries/issues/13)  
* Enabled Cte's where compatible with iSeries

