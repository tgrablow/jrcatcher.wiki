Default application infrastructure consists of 2 simple Docker containers:
- **jrc_mysql**: MySQL container with a database, which stores your data
- **jrc_app**: JRC application made with Spring Boot. UI is accessible by default by address http://localhost:7070/

## How to setup JRC

You need just to clone this project and run from the project root the following command:

`docker-compose up`

Wait around 1-2 minutes and once you observe the message:

`... Started JRequestCatcherApplication in 14.832 seconds (JVM running for 16.02)`

feel free to visit http://localhost:7070/ and check whether UI is accessible.

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_clear_database/root_page_clear_database.png)

If you need to customize default settings (application port, database name, database user or password) just amend .env file with your settings and restart an application.


***
Possible next articles to read:
* [Custom database setup: detailed example](https://github.com/tpolishchuk/jrcatcher/wiki/Custom-database-setup:-detailed-example)
* [How to add a new endpoint](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-add-a-new-endpoint)