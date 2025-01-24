Certain updates will require an update to the database schema. This can be configured to happen automatically by setting the `AUTO_UPDATE_DB` flag in the Docker Compose override file.

Caution will be taken to try to ensure data loss does not occur when these schema updates happen, but it is not guaranteed.

Regular database backups should be considered if data loss is a concern to you.

If you'd like to be extra cautious about these database migrations, you can set this flag to false and apply them manually.

[Here](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli) is some info about database migrations in EF Core.
