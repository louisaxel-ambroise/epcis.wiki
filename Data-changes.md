FasT&T repository supports multiple database providers to store EPCIS data (SqlServer, SQLite and PostgreSQL).

To apply database changes, you need to create one EF migrations for each supported provider. Thi can be specified in the command like this:

``dotnet ef migrations add migrationName --project src/Providers/FasTnT.Sqlite --startup-project src/FasTnT.Host -- --FasTnT.Database.Provider "Sqlite"``

``dotnet ef migrations add migrationName --project src/Providers/FasTnT.SqlServer --startup-project src/FasTnT.Host -- --FasTnT.Database.Provider "SqlServer"``

``dotnet ef migrations add migrationName --project src/Providers/FasTnT.Postgres--startup-project src/FasTnT.Host -- --FasTnT.Database.Provider "Postgres"``

Then the database can be updated with the command ``update-database`` as usual