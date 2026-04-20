## upGrad E‑Learning Platform (ASP.NET Core 8 + EF Core)

### What you get
- **4 UI pages** (Razor Pages + Bootstrap): `Dashboard`, `Courses`, `Quiz`, `Profile`
- **REST APIs** (DTO-based, proper status codes) under `/api/*`
- **EF Core + relationships** for: Users, Courses, Lessons, Quizzes, Questions, Results
- **Password hashing** (PBKDF2)
- **State across pages** using **localStorage** + persisted quiz results in DB
- **Automated tests** (xUnit) in `Elearning.Tests`
- **SQL Server table + query script**: `database/SqlServerScripts.sql`

### Run the website

From the repo root:

```powershell
dotnet run --project Elearning.Web
```

**IMPORTANT**: If you get "Couldn't find a project to run" error, use the command above exactly as shown.

Open the printed URL (usually `https://localhost:xxxx`).

Demo login (shown in footer):
- **Email**: `demo@elearning.com`
- **Password**: `Demo@123`

### Database provider

By default this project runs with **SQLite** (`elearning.db`) so it works even if SQL Server LocalDB isn’t installed.

To switch to **SQL Server** (recommended for your assignment):

1. Install **SQL Server Express LocalDB** (or use your own SQL Server instance).
2. Update `Elearning.Web/appsettings.json`:
   - Set `"DatabaseProvider": "SqlServer"`
   - Update `"ConnectionStrings:ElearningDb"` as needed
3. Apply migrations:

```powershell
dotnet tool restore
dotnet tool run dotnet-ef database update --project .\Elearning.Infrastructure\ --startup-project .\Elearning.Web\ --context Elearning.Infrastructure.Data.ElearningDbContext
```

### Run tests

```powershell
dotnet test
```

