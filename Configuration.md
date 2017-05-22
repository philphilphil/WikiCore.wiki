Configuration is currently done by editing the appsettings.json file.

Its possible to set the SiteTitle, which will be displayed in the header, enable the registration and change the path to the SQLite-file.
**By default registration is disabled**. This means, **one user** can register, after that, all registration-request will be denied when the "EnableRegistration"-setting is set to false.

    {
    "ApplicationConfigurations": {
        "SiteTitle": "WikiCore",
        "EnableRegistration": "false"
    },
    "ConnectionStrings": {
        "SqliteFileName": "WikiCore.db"
    },
    ...
    }