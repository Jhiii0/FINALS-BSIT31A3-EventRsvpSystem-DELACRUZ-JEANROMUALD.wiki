# 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

## Prerequisites

* [.NET 7 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) (or newer)
* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) (or a text editor like VS Code)
* A SQL Server instance, such as [SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) or SQL LocalDB (which is included with Visual Studio).

## 💻 How to Run

1.  **Clone the repository:**
    ```sh
    git clone [https://github.com/USER/REPO.git](https://github.com/USER/REPO.git)
    cd REPO
    ```

2.  **Configure the database connection:**
    * [cite_start]Open the `appsettings.json` file located in the `EventRsvpSystem.Web` project[cite: 14].
    * Find the `DefaultConnection` string inside `ConnectionStrings`.
    * Update it to point to your local SQL Server instance.
    
    *Example for SQL LocalDB (common with Visual Studio):*
    ```json
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=EventRsvpDb;Trusted_Connection=True;MultipleActiveResultSets=true"
    ```

3.  **Apply Database Migrations:**
    * Open a terminal or command prompt.
    * Navigate to the root folder of the `EventRsvpSystem.Web` project.
    * Run the following command to apply the migrations and create your database and tables:
    
    ```sh
    dotnet ef database update
    ```
    *(Note: This command uses the migration files located in the `EventRsvpSystem.Infrastructure` project to build the database specified in your connection string).*

4.  **Run the application:**
    * From the same `EventRsvpSystem.Web` directory, run the project:
    
    ```sh
    dotnet run
    ```
    
    * Open your web browser and navigate to the URL shown in the terminal (e.g., `http://localhost:5123`).

5.  **Register a User:**
    * [cite_start]The application uses ASP.NET Core Identity[cite: 15]. You will need to register a new user account using the "Register" link on the website to log in and create events.