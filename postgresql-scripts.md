First, we create a Docker container with Postgres database:
   
     docker create --name postgres-demo -e POSTGRES_PASSWORD=Welcome -p 5432:5432 postgres:11.5-alpine

Start container:

     docker start postgres-demo

Connection Info:

* **JDBC URL**: jdbc:postgresql://localhost:5432/conference_app
* **Username**: postgres
* **Password**: Welcome

Now we have the postgres database runing, but is empty. We have to create our database and run the scripts.

> :warning: If you are working in the playground [Play With Docker](https://labs.play-with-docker.com/) you have to pick the files and drag them to the browser window to upload them to the active session.

Connect to PSQL prompt from docker:

     docker exec -it postgres-demo psql -U postgres

Create the database:

     postgres=# create database conference_app;

Some postgress usefull commands:

| Command     | Description |
| ----------- | ----------- |
| \l or \list | List all databases present in the current database server|
| \c or \connect DBNAME | Connect to database named DBNAME|
|\dt or \dtables| List all database tables
 
> for exiting the postgres command line console we have to write **\q** command

Execute both scripts:

     docker cp create_tables.sql postgres-demo:/create_tables.sql
     docker exec -it postgres-demo psql -d conference_app -f create_tables.sql -U postgres

     docker cp insert_data.sql postgres-demo:/insert_data.sql
     docker exec -it postgres-demo psql -d conference_app -f insert_data.sql -U postgres

Once you execute the scripts you have the tables and the data you need.
![database diagram](https://github.com/Muyerina/wiki_resources/blob/main/docker-projects/postgresql-scripts/conference_app_diagram.png)