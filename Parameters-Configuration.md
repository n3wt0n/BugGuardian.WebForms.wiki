# Parameters Configuration
To assign the settings using the configuration file, just edit the Web.config.

Add this line in the _configSections_ section:
```Xml
<configSections>
    [...]
    <section name="BugGuardianConfiguration" type="DBTek.BugGuardian.Config.BugGuardianConfiguration, DBTek.BugGuardian.Standard" restartOnExternalChanges="false" requirePermission="false" />
    [...]
</configSections>
```

Then, add this block anywhere in the config file:
```Xml
<BugGuardianConfiguration>
    <BugGuardianSettings>
        <add key="Url" value="https://XXXXX.visualstudio.com" />
        <add key="Username" value="USER_NAME" />
        <add key="Password" value="PASSWORD" />
        <!-- Optional: team collection name -->
        <add key="CollectionName" value="DefaultCollection" />
        <add key="ProjectName" value="PROJECT_NAME" />
        <!-- Optional -->
        <add key="AvoidMultipleReport" value="true" />
    </BugGuardianSettings>
</BugGuardianConfiguration>
```