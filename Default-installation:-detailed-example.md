Default application infrastructure consists of 2 simple Docker containers:
- jrc_mysql: MySQL container with a database, which stores your data
- jrc_app: JRC application made with Spring Boot. UI is accessible by default by address http://localhost:7070/