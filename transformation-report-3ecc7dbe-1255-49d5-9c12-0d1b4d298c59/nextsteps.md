# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Validation and Testing

### 1. Restore Dependencies

Run the following command from the solution root to ensure all NuGet packages are properly restored:

```bash
dotnet restore
```

Verify that no warnings or errors appear during the restore process, particularly around package compatibility or missing dependencies.

---

### 2. Build the Solution

Perform a full solution build to confirm the error-free state is consistent across all configurations:

```bash
dotnet build --configuration Release
```

Check the output for any warnings that may indicate deprecated APIs, nullable reference issues, or platform-specific concerns that were not caught as errors.

---

### 3. Run Unit Tests

Execute the test project to verify that existing business logic behaves as expected after the transformation:

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

Review the test results for any failures or skipped tests. If tests are failing, examine whether the failures are due to the migration itself or pre-existing issues.

---

### 4. Verify the Web Application Runs Locally

Start the web application and confirm it runs without runtime errors:

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

Navigate to the application in a browser and exercise the primary workflows, such as browsing books, to confirm that the application behaves correctly at runtime.

---

### 5. Verify the Data Layer

Confirm that the data layer connects and operates correctly against your target database. If the project uses Entity Framework Core, check that migrations are up to date:

```bash
dotnet ef migrations list --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

If there are pending migrations or if the schema has changed during transformation, apply them to a non-production database first:

```bash
dotnet ef database update --project app/Bookstore.Data/Bookstore.Data.csproj --startup-project app/Bookstore.Web/Bookstore.Web.csproj
```

---

### 6. Review the CDK Project

Inspect `Bookstore.Cdk` to confirm that any infrastructure definitions still align with the updated application structure. Verify that environment-specific configuration values, such as connection strings and resource names, are correctly referenced.

---

### 7. Check Target Framework Compatibility

Confirm that all projects are targeting the intended .NET version:

```bash
dotnet --version
```

Cross-reference this with the `<TargetFramework>` entries in each `.csproj` file to ensure consistency across the solution.

---

### 8. Review Configuration Files

Inspect `appsettings.json` and any environment-specific variants such as `appsettings.Production.json` in the `Bookstore.Web` project. Confirm that:

- Connection strings are valid for the target environment.
- Any settings that were previously stored in `Web.config` or `App.config` have been correctly migrated to the new configuration system.

---

### 9. Publish the Web Application

Once local validation is complete, produce a published output to confirm the application packages correctly:

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Review the contents of the `./publish` directory to ensure all required files, including static assets and configuration files, are present.