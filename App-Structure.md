# App Structure

* app/
    * Components
        * LandingComponent (Contains login, register, logout)
        * TodoDashboard
            * TodoDashboardComponent (Where everything is assembled)
            * AddComponent (Add a todo)
            * SortComponent (accepts a list of todo's as an argument and filters them based on user sel)
            * TodayComponent (Displays all todo's due today)
            * ThisWeekComponent (Display's all todo's due this week)
            * OverDueComponent (Displays all over due todo's, should have a badge in sidebar)
            * ProjectsComponent (Displays a list of all todo projects, CRUD)
        * ProfileSettingsComponent (update, delete, reset password)
        * UserManagementComponent (Manage users of app)
    
    * Middleware
        * GuardMiddleware (Protects Authenticated Routes)

    * Models
        * User
        * Todo

    * Routes
        * Routes

    * Services
        * AuthService (Login, logout, register, deals with token and user persistence as well)
        * HttpService (Wrapper around ng Http, sets headers on every request)
        * TodoService
        * ProfileSettingsService
        * UserManagementService
          
