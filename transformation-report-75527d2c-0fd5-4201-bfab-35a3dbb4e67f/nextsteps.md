# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Summary

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a full NuGet package restore to ensure all dependencies are resolved correctly in the new target framework:

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages that may need to be updated.

---

## 2. Build the Entire Solution

Perform a clean build of the solution to confirm there are no compilation issues:

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types or obsolete APIs, as these can indicate areas of the code that may behave differently under cross-platform .NET.

---

## 3. Run Unit Tests

Execute the test suite in `Bookstore.Domain.Tests` to verify that domain logic behaves as expected after the migration:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results carefully. Any failing tests should be investigated to determine whether they are caused by behavioral differences between .NET Framework and cross-platform .NET, such as changes in:

- String comparison and culture handling
- File path separators
- Timezone handling
- Serialization behavior

---

## 4. Validate the Data Layer

Open `Bookstore.Data` and confirm the following:

- Any Entity Framework or database access code is using a version of EF Core compatible with the new target framework.
- Connection strings and database provider packages (e.g., `Microsoft.EntityFrameworkCore.SqlServer`) are updated to their cross-platform .NET compatible versions.
- Run any available database migrations to confirm schema compatibility:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj
```

---

## 5. Validate the Web Project

Run the `Bookstore.Web` project locally to confirm it starts and serves requests correctly:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Check the following:

- All routes resolve correctly.
- Static files are served as expected.
- Any authentication or session handling works correctly, as these areas can differ between .NET Framework and cross-platform .NET.
- Review `Program.cs` and any middleware configuration to ensure it follows the current ASP.NET Core conventions.

---

## 6. Validate the CDK Project

Open `Bookstore.Cdk` and confirm that all infrastructure definitions are accurate for the target deployment environment. Ensure that any environment-specific configuration values (such as region, account, or resource names) are correctly set.

Synthesize the CDK stack to verify it produces valid output:

```bash
cdk synth
```

---

## 7. Review Configuration Files

Check `appsettings.json` and any environment-specific variants (`appsettings.Development.json`, `appsettings.Production.json`) to ensure:

- Connection strings are correct.
- Any configuration keys that were previously stored in `Web.config` or `App.config` have been properly migrated.
- Secrets are not stored in source-controlled configuration files.

---

## 8. Cross-Platform Smoke Test

If the intent is to run on Linux or macOS, perform a test run on the target operating system to catch any remaining platform-specific issues such as:

- Case-sensitive file paths
- Windows-specific API calls that may have been missed during transformation
- Platform-dependent third-party library behavior