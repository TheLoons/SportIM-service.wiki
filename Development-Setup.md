### Prerequisites
* Intellij Ultimate 13+
* Maven
* Java 7+
* MySQL database

### Database setup
After cloning the SportIM-service git repository, you'll need access to a SportIM MySQL database. If you already have access to one, you may skip this section.

To clone the main SportIM-service database structure, first create a new database on your MySQL instance. Then, run the `dbbuildscript.sql` script in the `scripts` directory against your new database. All needed tables are created by this script.

### Building and running the project
To build the service project, from your SportIM-service directory, run `mvn clean package`. This will build the project and generate a war file (`sportim.war`) in the `target` directory.

To run your built project, set the following environment variables:
* `DATABASE_URL` - the jdbc connection URL for your database instance, including the database name (ex: `jdbc:mysql://www.mydatabasehost.com/mysportimdb?autoReconnect=true&interactiveClient=true`)
* `DATABASE_USER` - the user to connect to the database as
* `DATABASE_PWD` - the database user's password
* `ENCRYPTION_PASSWORD` - password to use for authentication token encryption
* `PORT` - the port you want to run the service on

Run the service from your root SportIM service directory with:

`target/dependency/jetty-runner.jar --port $PORT target/sportim.war`

### Intellij Setup
This section contains an overview of how to set up the SportIM service for development in Intellij. Intellij Ultimate is required if you want to build web artifacts outside of the Maven build.