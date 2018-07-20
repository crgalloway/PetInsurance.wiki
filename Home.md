Welcome to the PetInsurance wiki!

This project was created as a coding prompt received during the application process to an insurance company.  The prompt was to create a simple database and ASP.Net MVC project allowing users to interact with this.

The ProblemC.sql needs to be run in MySQL to create the database needed for the app.  Additionally, an appsettings.json file needs to be created in the root folder with connection a connection string:

"DBInfo": {
    "Name": "MySQLconnect",
    "ConnectionString": "server=xxx;userid=xxx;password=xxx;port=xxx;database=xxx;SslMode=None"
  }

This was not included in the project as a measure of security.