### Prerequisites
* Intellij Ultimate 13+
* Maven
* Java 7+
* MySQL database

### Database setup
After cloning the SportIM-service git repository, you'll need access to a SportIM MySQL database. If you already have access to one, you may skip this section.

To clone the main SportIM-service database structure, first create a new database on your MySQL instance. Then, run the `dbbuildscript.sql`, `statsdbbuildscript.sql`, `soccerdbbuildscript.sql`, and `ultimatedbbuildscript.sql` scripts in the `scripts` directory against your new database. All needed tables are created by this script.

### Building and running the project
To build the service project, from your SportIM-service directory, run `mvn clean package`. This will build the project and generate a war file (`sportim.war`) in the `target` directory.

To run your built project, set the following environment variables:
* `DATABASE_URL` - the jdbc connection URL for your database instance, including the database name (ex: `jdbc:mysql://www.mydatabasehost.com/mysportimdb?autoReconnect=true&interactiveClient=true`)
* `DATABASE_USER` - the user to connect to the database as
* `DATABASE_PWD` - the database user's password
* `ENCRYPTION_PASSWORD` - password to use for authentication token encryption
* `PORT` - the port you want to run the service on
* `SENDGRID_PASSWORD` - the password for your SendGrid account (used for sending alert emails)
* `SENDGRID_USERNAME` - the username for your SendGrid account (used for sending alert emails)
* `TWILIO_ACCOUNT_SID` - your Twilio account SID (used for sending alert texts)
* `TWILIO_AUTH_TOKEN` - your Twilio auth token (used for sending alert texts)

Run the service from your root SportIM service directory with:

`target/dependency/jetty-runner.jar --port $PORT target/sportim.war`

### Intellij Setup
This section contains an overview of how to set up the SportIM service for development in Intellij. Intellij Ultimate is required if you want to build web artifacts outside of the Maven build.

In Intellij:

1. Choose File -> Import Project
2. Navigate to your cloned SportIM-service repository
3. Select the 'pom.xml' file
4. Click 'Next' after verifying the default settings for the project files are satisfactory
5. Click 'Next' again to confirm the snapshot version of the project
6. Choose your JDK and click 'Next'
7. Choose a project name and click 'Finish'

### IntelliJ Run Configuration
You can set up a run configuration in Intellij to help you build, run, and debug the SportIM service.

In Intellij:

1. Verify that the Maven project is current by choosing View -> Tool Windows -> Maven Projects.
2. Select your service project and click the re-import button (circling arrows).
3. Set up a run configuration to clean the project:
    1. Expand your project in the Maven Projects window.
    2. Expand the `Lifecycle` folder.
    3. Right-click `clean` and choose `Create <project-name>[clean]`. Click 'Ok' to accept the defaults.
    4. Do the same for the `package` target.
4. Run the `package` target.
5. Set up a run configuration to run jetty-runner:
    1. Choose Run -> Edit Configurations from the menu bar.
    2. Click the `+` to add a new configuration and choose `JAR application`.
    3. In 'Path to JAR' select `jetty-runner.jar` from the `target/dependency` directory in the SportIM service project.
    4. In 'Program Arguments' enter `--port $PORT target/sportim.war`.
    5. In 'Environment Variables' enter the variables discussed in **Building and running the project** above.
    6. In 'Before Launch' select `+`, select 'Another Run Configuration' and choose the `<project-name>[clean]` target.
    7. Do the same for the `<project-name>[package]` target.
    8. Give your run configuration a name at the top, and click 'Apply'.

You can now run the SportIM service! Navigate to http://localhost:$PORT/rest/directory to verify that it is up.