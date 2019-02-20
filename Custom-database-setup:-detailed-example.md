Let's imagine that you have your nice custom MySQL server set up and running and you want to store your test data exactly there. 

No worries, for this purpose you have the following files in project root directory:
* **.env.custom.db** - your project settings for custom database setup. Please, do not forget to specify MYSQL_ROOT_PASSWORD value if it exists and is not blank
* **run-on-custom-db.sh** - script, which will create your JRC user and a database and run **jrc_app** container connected to the specified database

## Example

Let's say, you have started your local MySQL and want to store test data in 'local_jrc' database. You need to have the following data in your _.env.custom.db_ before starting JRC:

```
APP_PORT=7070

SPRING_PROFILES_ACTIVE=customdb

MYSQL_HOST=host.docker.internal
MYSQL_PORT=3306

MYSQL_DATABASE=local_jrc
MYSQL_USER=jrc
MYSQL_PASSWORD=jrc

MYSQL_ROOT_PASSWORD=PLEASE SPECIFY HERE
MYSQL_ALLOW_EMPTY_PASSWORD=yes
```

After _.env.custom.db_ is populated, run:

`sh run-on-custom-db.sh -u -d`

Where:
 -u: an option to create JRC user with name 'jrc' and password 'jrc' (can be changed in _.env.custom.db_)
 -d: an option to create JRC database 'local_jrc'

In case if you forget it, you can always run `sh run-on-custom-db.sh -h` to remind the purpose of the options above.

Once the application is started, you will the following log message:

`... Started JRequestCatcherApplication in 20.539 seconds (JVM running for 21.425)`

Now feel free to visit http://localhost:7070/ and check whether UI is accessible :)

![](https://github.com/tpolishchuk/jrcatcher/raw/master/docs/screens/how_to_clear_database/root_page_clear_database.png)

***
Possible next articles to read:
* [How to add a new endpoint](https://github.com/tpolishchuk/jrcatcher/wiki/How-to-add-a-new-endpoint)