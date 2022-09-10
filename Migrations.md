1. Open Package Manager Console
1. Set default project to persistence
1. add-migration migration-name
1. update-database

#### keep connection string sync in NoNameContextFactory.cs (migration helper) and in DbOptions.cs (extension)

#### For Azure:
1. dotnet ef migrations add migrationName --project Persistence
2. Set connection string manually in MigrationHelper.cs 
3. dotnet ef database update --project .\API\

#### For Initial project 
1. dotnet tool install dotnet-ef --global
1. dotnet ef database update --project .\API\


#### Update for 2022 & Rider
### Add migration
1. set connection string in MigrationsHelper.cs manually
2. dotnet ef migrations add MigrationName --project .\src\NNA.Persistence\
3. dotnet ef database update --project .\src\NNA.Persistence\

### for safe update of prod db 
dotnet ef migrations script --project .\src\NNA.Persistence\ --idempotent -v -o ./scripts/idempotent.sql
and run script after deployment





