# Step by step
1. Open [Google Apps Script Editor](https://script.google.com/d/1U5hiMV1dNYjkMtjuPUxiN2URJxoVxq6Uc01GarGrKiUu_Mr7x0PrQier/edit?splash=yes)
1. Rename the project
1. Write some functions
1. File > Save
1. Publish > Deploy as API executable
1. Write some version and deploy
1. Save the Current API ID => later used as “Script ID”

# Java
1. Resources > Developers Console Project
1. Click the link to open console
1. Search for “Google Apps Script Execution API”, click it and then Enable it
    * This allows access to script API from the given script
1. Credentials > Add credentials > OAuth 2.0 client ID > Other > {some_name} > Create
1. Download JSON and use it as a resource
1. Copy/paste the project from the tutorial
    * `APPLICATION_NAME = {some_name}`
    * `SCRIPT_ID = {see above: Current API ID}`
    * Saves data to `.credentials/script-java-quickstart.json` to prevent authenticating in later uses
    * See `SCOPES`
        * Determines allowed services, must match with Google Apps Script Editor > File > Project properties > Scopes
            * For example:
                * https://www.googleapis.com/auth/drive
                * https://www.googleapis.com/auth/spreadsheets

# Troubleshooting

## 401 Unauthorized
* See `SCOPES`, these must match!
* See http://stackoverflow.com/questions/35419614/google-apps-script-and-execution-api-latest-version-of-script-throws-error 

## Script function not found
* Use `setDevMode(true)` for the request
* It is supposed to load only deployed script, whereas `devmode=true` loads the current one, it does not appear to work though, use `devmode=always` 

# References
* "Create a Target Project for the Apps Script ... - Google Developers." 2015. 16 May. 2016 <https://developers.google.com/apps-script/guides/rest/quickstart/target-script>
* "Java Quickstart | Apps Script | Google Developers." 2015. 16 May. 2016 <https://developers.google.com/apps-script/guides/rest/quickstart/java>
