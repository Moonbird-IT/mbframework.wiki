### Getting started
 
To use the framework, you will simply need to include the file “framework.php” in your PHP script:
 
    include('framework.php');
 
This will first create a set of custom exceptions and will then include the main loader component that handles the inclusion of classes in your code. Next it will include the ini file lister and reader component and a central registry that will later-on hold the configuration information of the current project. It will also read and save the stage information into the registry for later use and will then read and save all configuration information inside the registry.
 
### Including classes
 
To include classes inside your code, use the “uses” command that can take a list of classes to be included:
 
    uses(
      'de.moonbird.common.exception.enum.ExceptionCode',
      'de.moonbird.common.registry.Registry',
      'de.moonbird.common.configuration.IniFileLister',
      'de.moonbird.common.configuration.IniFileReader'
    );
 
The above example is taken from the framework.php file and will include the framework classes from the “src” folder, the “.” (dot character) will be translated into a slash/backslash (depends on system) and the file suffix “.class.php” will be appended. The above translates to:
 
    include_once('src/de/moonbird/common/exception/enum/ExceptionCode.class.php');
    include_once('src/de/moonbird/common/registry//Registry.class.php');
    include_once('src/de/moonbird/common/configuration/IniFileLister.class.php');
    include_once('src/de/moonbird/common/configuration/IniFileReader.class.php');
 
### Accessing configuration parameters
 
Use the static “Configuration” class to access the parameters from the files located in the current stage’s configuration files:
 
    $shortName = Configuration::get('project', 'shortname');
 
The above example corresponds to the project file “etc/prod/project.ini” with the following file structure:

    shortname="MP"
    name="My project"  

You can also use sections, e.g., to better separate entries:

    $connectionString = Configuration::get('database', 'app', 'url');

For file "etc/prod/database.ini" with content like:

    [app]
    url="oracle://MY_SERVER:1433/SIG?user=password"

There is a special instance of the `Configuration` class available called `DatabaseConfiguration`, which is just used to shorten the calls, as it will always use the "database.ini" file. To use it in case of the above configuration, a call would look like this:

    $connectionString = DatabaseConfiguration::get('app', 'url');

It will return an array with the values left of the equal sign as array keys and right hand side values as array values.
 
A single key from the above array could be accessed using:
 
    $uriAction = Configuration::get('access-rules', 'public', ‘_ACTION’);
 
### Connecting to a database
 
To create a database connection, use the static class “ConnectionBuilder” (which will use the “Connection” class representing a factory to create and return the required specific database class). The connection can be created with one of the following methods:
 
    ConnectionBuilder::fromDatabaseIni('dbident');
 
(which will use the “url” parameter for section “dbident” from file “etc/prod/database.ini”):
 
Alternatively you may pass in the URL instead of using the reference to the database.ini entry:
 
    ConnectionBuilder::fromUrl("mssql://hostname/db?user=pass");
 
Currently only “mssql”, “oracle” and “sqlsrv” are supported, each of them relies on the required PHP extension i.e. “php_mssql.dll”.