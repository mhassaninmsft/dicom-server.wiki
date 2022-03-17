Welcome to the dicom-server wiki!

1. `dicom-server\src\Microsoft.Health.Dicom.Core\Modules\ServiceModule.cs` : contains many of the different service classes found ion the project

2. Classess responsible for parsing the dicom tags
```
services.AddTransient<IQueryParser<QueryExpression, QueryParameters>, QueryParser>();
services.AddTransient<IQueryParser<BaseQueryExpression, BaseQueryParameters>, WorkitemQueryParser>();
```
3. SQL Server Dependency injection site `dicom-server\src\Microsoft.Health.Dicom.SqlServer\Registration\DicomSqlServerRegistrationExtensions.cs` 

