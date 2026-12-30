# DotNet CRUD API

A practice Web API for users and posts, built while learning CRUD APIs with ASP.NET Core.

**Live Swagger:** https://moheyfirstapiproject.flyasp.net/swagger/index.html

## Tech stack

- .NET 10 / ASP.NET Core Web API
- SQL Server with stored procedures
- Dapper
- JWT authentication, PBKDF2 password hashing
- Swagger (Swashbuckle)

## Endpoints

🔒 = requires the `Authorization: Bearer <token>` header.

### Auth

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/Auth/Register` | | Create an account |
| POST | `/Auth/Login` | | Returns a JWT, valid for 1 day |
| GET | `/Auth/RefreshToken` | 🔒 | Returns a new token |
| PUT | `/Auth/ResetPassword` | 🔒 | Change your own password |

### Posts

| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/Post/Posts/{postId}/{userId}/{searchParam}` | 🔒 | Filter posts. Use `0`, `0`, `None` to skip a filter |
| GET | `/Post/MyPosts` | 🔒 | Posts of the logged-in user |
| PUT | `/Post/UpsertPost` | 🔒 | Create a post (`postId = 0`) or update one |
| DELETE | `/Post/Post/{postId}` | 🔒 | Delete one of your posts |

### Users

| Method | Route | Auth | Description |
|---|---|---|---|
| GET | `/UserComplete/GetUsers/{userId}/{isActive}` | 🔒 | List users. `userId = 0` returns all; `isActive = false` does not filter |
| PUT | `/UserComplete/UpsertUser` | 🔒 | Create or update a user |
| DELETE | `/UserComplete/DeleteUser/{userId}` | 🔒 | Delete a user |
| GET | `/UserComplete/TestConnection` | 🔒 | Database time |

### Health checks

| Method | Route | Description |
|---|---|---|
| GET | `/Test` | Confirms the app is running |
| GET | `/Test/TestConnection` | Confirms the database connection |

## Run locally

Requirements: [.NET 10 SDK](https://dotnet.microsoft.com/download) and SQL Server (Express is enough).

1. Clone the repository.

   ```bash
   git clone https://github.com/MahmoudMoheyEldeen/dotnet-crud-api.git
   cd dotnet-crud-api
   ```

2. Prepare the database. Create a database named `DotNetCourseDatabase` with a `TutorialAppSchema` schema and these tables:

   | Table | Columns |
   |---|---|
   | `Users` | `UserId` (identity), `FirstName`, `LastName`, `Email`, `Gender`, `Active` |
   | `UserSalary` | `UserId`, `Salary` |
   | `UserJobInfo` | `UserId`, `Department`, `JobTitle` |
   | `Auth` | `Email`, `PasswordHash`, `PasswordSalt` |
   | `Posts` | `PostId` (identity), `UserId`, `PostTitle`, `PostContent`, `PostCreated`, `PostUpdated` |

   Then run [`SQL/EnsureStoredProcedures.sql`](SQL/EnsureStoredProcedures.sql). It creates the stored procedures only, not the tables.

3. Copy `appsettings.example.json` to `appsettings.json`, then set your connection string, `PasswordKey` and `TokenKey` (64 characters or more). `appsettings.json` is ignored by git.

4. Run the API.

   ```bash
   dotnet run --launch-profile https
   ```

5. Open https://localhost:5001/swagger. Call `/Auth/Register`, then `/Auth/Login`, click **Authorize** and paste the token.

## Known limitations

This is a learning project, not production code:

- There are no roles: any logged-in user can read, update and delete users.
- Updating a post does not check that it belongs to the logged-in user.
