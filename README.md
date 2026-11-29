# MySQLEFConcurrencyBug

A minimal reproduction of optimistic concurrency with Oracle's MySQL provider for
Entity Framework Core (`MySql.EntityFrameworkCore` 8.0.5 on EF Core 8.0.7, .NET 8).

## What it does

`Program.cs` maps a `Person` whose `Name` and `SocialSecurityNumber` are concurrency
tokens, then:

1. drops and recreates the database and inserts one person;
2. loads that person in two separate contexts;
3. saves a change to `Name` and `PhoneNumber` from the first context;
4. saves a different change to the same columns from the second context.

EF Core's contract is that step 4 throws `DbUpdateConcurrencyException`, because
`Name` changed after the second context read it. Run it to see what the provider does.

## Run it

You need a MySQL server you can drop a database on: the program deletes and recreates
the database named in the connection string.

```bash
dotnet run --project MySQLEFConcurrencyBug -- "server=localhost;database=concurrency_tests;user=root;password=<password>"
```

EF Core's SQL is written to the debug logger, with sensitive data logging on.
