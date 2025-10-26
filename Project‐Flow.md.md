# ⚙️ Project Flow

This section describes the application's lifecycle, from startup to handling a user interaction.

## 1. Application Startup

[cite_start]This is the step-by-step flow when the project is first run[cite: 33].

1.  [cite_start]**Execution:** The user runs the project, which executes the `Program.cs` file[cite: 34].
2.  [cite_start]**Configuration:** The app reads settings from `appsettings.json`, primarily to get the database `DefaultConnection` string[cite: 35].
3.  [cite_start]**Service Registration (Dependency Injection):** `Program.cs` registers all necessary services with the application's service container[cite: 36]. [cite_start]This tells the app how to create an instance of a class when it's needed[cite: 37]. Key registrations include:
    * [cite_start]`builder.Services.AddDbContext<ApplicationDbContext>(...)`: Sets up the database connection[cite: 38].
    * [cite_start]`builder.Services.AddDefaultIdentity<IdentityUser>(...)`: Configures the user login and registration system[cite: 39].
    * [cite_start]`builder.Services.AddScoped<IEventService, EventService>()`: Maps the `IEventService` interface to its `EventService` implementation[cite: 40].
    * [cite_start]`builder.Services.AddScoped<IRsvpService, RsvpService>()`: Does the same for the RSVP service[cite: 41].
4.  [cite_start]**Middleware Pipeline:** The app builds its request pipeline, which defines how every HTTP request is handled (e.g., routing, authentication, authorization)[cite: 42].
5.  [cite_start]**Database Seeding:** The `SeedData.Initialize(services)` method is called to populate the database with initial data if it's empty[cite: 43].

## 2. Example Flow: User RSVPs for an Event

[cite_start]This is what happens when a user clicks "RSVP" on an event[cite: 44].

1.  **User Request:** A user is on the "Event Details" page and submits the RSVP form. [cite_start]This sends an HTTP POST request to the `/Rsvp/Create` endpoint[cite: 45, 46].
2.  [cite_start]**Routing:** The ASP.NET routing middleware sees the URL and directs the request to the `Create` action on the `RsvpController`[cite: 47].
3.  **Controller Action:**
    * The `RsvpController`'s `Create` method is executed. [cite_start]Because `IRsvpService` was registered in `Program.cs`, the controller automatically receives an instance of `_rsvpService` in its constructor[cite: 49].
    * [cite_start]The method validates the user's input[cite: 50].
    * [cite_start]It then calls the service layer: `RsvpResult result = await _rsvpService.AddRsvpAsync(rsvpData);`[cite: 51].
4.  **Service Logic:**
    * [cite_start]Inside the `RsvpService` (in the `.Services` project), the `AddRsvpAsync` method runs[cite: 53].
    * [cite_start]It uses its injected `ApplicationDbContext` (from the `.Infrastructure` project) [cite: 54] to perform business logic, such as:
        * [cite_start]Checking if the `rsvpData.EventId` exists[cite: 55].
        * [cite_start]Checking if the user's email is already registered for this event[cite: 56].
        * [cite_start]Checking if the event's attendee count is less than its capacity[cite: 57].
5.  **Database Transaction:**
    * [cite_start]If all checks pass, it saves the new `Rsvp` entity to the database and returns `RsvpResult.Success`[cite: 58].
    * [cite_start]If a check fails, it returns an error like `RsvpResult.EventFull`[cite: 59].
6.  **Controller Response:**
    * [cite_start]The `RsvpController` gets the `RsvpResult` back from the service[cite: 61].
    * [cite_start]It uses a `switch` statement to set a `TempData` message for the user (e.g., "Thank you for your RSVP!" or "Sorry, this event is already full.")[cite: 62].
7.  [cite_start]**Redirect:** The controller redirects the user back to the "Event Details" page, which will display the new message[cite: 63].