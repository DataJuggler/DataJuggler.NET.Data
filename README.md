# News & Updates

12.31.2026 v11.2.0: This project now targets both .NET 10 and .NET 11. DataJuggler.UltimateHelper and
DataJuggler.Cryptography were both updated to 11.1.0, which also target both. There are no code changes in this version.

12.31.2026 v11.1.0: BigInt support. SQL Server bigint columns now generate long properties in CSharpClassWriter.ConvertDataType,
DataRow.IsNumericDataType and StaticIsNumericDataType now treat BigInt as numeric, and DataField.ConvertDataType maps "bigint" to BigInt.
StoredProcedure.cs now uses Microsoft.Data.SqlClient instead of the old System.Data.SqlClient. This version was compared
against DataJuggler.Net (the .NET Framework version) and both now have the same BigInt support.

Correction: The 10.10.2026 entry said CSharpClassWriter.ConvertDataType writes decimal for Decimal and Currency (money)
fields and long for BigInt. That was true for one day. On 10.11.2026 I restored CSharpClassWriter from the .NET Framework
version, which did not have those changes, so they were lost. This release puts them back. Decimal and Currency (money)
fields now write decimal properties again, and DataTier.Net reads them with DataHelper.ParseDecimal. Lesson learned:
leave better notes before restoring a class.

12.29.2026: Some packages were updated including a MS Vulnerable package. 

11.14.2026: I renamed all the enums to .NET (capitalized) for TargetFrameworkEnum. Sorry for breaking this,
it has bothered me for years.

11.13.2026: Microsoft.Data.SqlClient was updated.

11.11.2026: This project was updated to .NET 11. System.Security.Cryptography.Pkcs to version 11.0.
Still waiting on Microsoft.Data.SqlClient 7.1.12 that is supposed to drop today, but hasn't. I will update
this project again when it drops.

11.1.2026: I had to update System.Security.Cryptography.Pkcs because Microsoft.Data.SqlClient
references a vulnerable version. 

10.11.2026: I realized DataManager and CSharpClassWriter were actually newer code in 
DataJuggler.Net (the .NET Framework version of this project). I restored these 2 classes.

10.10.2026:

SQLDatabaseConnector.ParseDataType now supports datetime2, smalldatetime, tinyint, bigint (BigInt), 
text and ntext (String), real (Double), smallmoney (Currency), and varbinary, binary and image (Binary). 
decimal and numeric now map to Decimal instead of Double, and money maps to Currency.

SQLDatabaseConnector.LoadDataFieldsSchema now reads DATETIME_PRECISION, and stores it in 
DataField.Precision for datetime2 columns (the 0 in datetime2(0)). smallmoney columns now load as Currency.

CSharpClassWriter.ConvertDataType now writes decimal properties for Decimal and Currency fields 
(was double), and long for BigInt fields (was not supported).

SqlHelper: Removed the ExecuteXmlReader and ExecuteXmlReaderTypedParams methods (FOR XML queries).

10.8.2026: 

Database.GetForeignKeysForColumn(DataTable table, string columnName) 
returns the foreign keys that use a column, both the table's own foreign keys on that column and foreign keys in other tables that reference it.
DataTable.GetIndexesForColumn(string columnName), GetCheckConstraintsForColumn(string columnName) and GetDefaultValueConstraintsForColumn(string columnName) return the indexes, check constraints and default value constraints that use a column.

Fixed DataTable.PrimaryKey always returning null in the .NET 10 version. 

Fixed DataField.Clone. The includeFieldValue check was inverted, 
Loading was reset on the original field instead of the clone, and 
DBFieldName, DBDataType, Precision, Scale, DefaultValue, HasDefault, 
IsAutoIncrement and IsReadOnly are now copied. 

9.25.2026: Major update to LoadDatabaseSchema methods. Indexes and Foreign Key Constraints now
properly handle composite fields (more than one field). Default Value Constraints not capture the
definition and are not limited to numbers. DB Compare updates are coming today.

9.24.2026: I realized my foreign key constraint and index schema reading was wrong.
I wasn't taken into account composite keys consisting of more than 1 field. This realse
now reads all the columns for Indexes and Constraints, and I will be updating DB Compare
soon with this new release.

3.4.2026: Four Nuget packages were updated.

1.21.2026: I added .NET10 to TargetFrameworkEnum. Excelerate is getting updated is why.

12.28.2025: I added a new interface IGridValueProvider. This is used by DataJuggler.Blazor.Components.Grid
and DataTier.NET. Working to make it easy to display data in a grid.

# Major Rename - DataJuggler.NET.Data

11.21.2025: This project was updated to .NET 10. I renamed this project to DataJuggler.NET.Data so
a new version doesn't have to be created every year. I had a design flaw in 2019 and went with it for 6 years.

11.19.2024: This project was updated to .NET 9. 

9.13.2024: NuGet packages DataJuggler.UltimateHelper and Microsoft.Data.SqlClient were updated.

5.19.2024: A new video was created for DataTier .Net, which is powered by this project

First Ever Opensource Saturday - Sunday Edition
https://youtu.be/uxa1xR6xpzk

12.26.2023: TargetFrameworkEnum was updated to include .NET8

11.20.2023: DataJuggler.UltimateHelper was updated.

11.14.2023: DataJuggler.NET8 is has been released!

8.9.2023: .NET 8 has been released. All the code is the same as the .NET 7 version, except some of the features
for DataTier.Net have been removed as the DataWatcher.cs class is no longer created.

DataJuggler.Net 8 will power the following projects by November. Currently these projects are on .NET 7.

DB Compare
https://github.com/DataJuggler/DBCompare

DB Compare reads the database schema and compares two SQL Server databases and displays a report
of any schema differences. The generate scripts feature is a work in progress.

Another project that uses this and is open source is:

DataJuggler.Excelerate
https://github.com/DataJuggler/Excelerate

Nuget DataJuggler.Excelerate

Live Demo
https://excelerate.datajuggler.com

Code Generate C# Classes From Excel Header Rows

Blazor Source Code For Above Site

Blazor Excelerate

https://github.com/DataJuggler/Blazor.Excelerate

And my latest project is SQL Snapshot

Nuget DataJuggler.SQLSnapshot
https://github.com/DataJuggler/SQLSnapshot

Export an entire SQL Server database to Excel including all rows with 3 lines of code.

-

Another site that is powered by an earlier version of DataJuggler.NET8 is, and is my favorite project.

DataTier.Net
https://github.com/DataJuggler/DataTier.Net

DataTier.Net is an Entity Framework alternative that uses all stored procedures.

If you feel any of the projects are worth the price of free, please leave a star on Git Hub and / or
subscribe to my YouTube channel.

https://youtube.com/DataJuggler

Thanks,

Corby / Data Juggler












