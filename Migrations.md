1. Open Package Manager Console
1. Set default project to persistence
1. add-migration migration-name
1. update-database

#### keep connection string sync in NoNameContextFactory.cs (migration helper) and in DbOptions.cs (extension)
#### to update prod db run commands with appropriate appsettings.QA.json file in migration helper.