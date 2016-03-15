### Unpacking and adding it to PHP’s include path
 
To use the framework it is recommended to copy/unzip the framework files to a destination of your choide and to add the path to the framework main directory (the one containing the folders “src” and “framework”) to php.ini’s include_path, i.e.
 
    include_path = ".;C:\Projekte\framework"
 
Otherwise you will have to use the full path to the framework in case you wish to include it in one of your applications.
 
### Setting up the stage
 
To define the wanted stage, you will need to set up an environment variable on the system with the name “STAGE” (all uppercase) with the value representing the name of the directory the configuration files reside in. In most cases this will be “prod” and “dev” with the corresponding folders located in the “etc” directory of the given project, i.e. a stage “dev” will translate to the ini directory:
 
    “etc/dev/”
 
inside the project (*not* framework) directory.

If the STAGE variable is not present, the application will be interpreted as productive, therefor the "etc/prod" configuration files will be used.

### Securing your “etc” directory
 
If using the “etc” directory it is required to secure it against web access. There are two recommended actions to achieve this:
1. Use a subfolder inside your project that holds the parts accessible by web, i.e. the folder “public”, set this directory up as home directory for the virtual directory to not allow direct access to the ini files
2. Set up your webserver to not serve ini files: including and reading the files from within PHP will still be possible, only directly downloading / accessing the files will be forbidden
 
**That’s it; you are now ready to use the mbFramework.**