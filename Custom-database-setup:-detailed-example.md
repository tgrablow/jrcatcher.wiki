Let's imagine that you have your nice custom MySQL server set up and running and you want to store your test data exactly there. 

No worries, for this purpose you have the following files in project root directory:
* .env.custom.db - your project settings for custom database setup. Please, do not forget to specify MYSQL_ROOT_PASSWORD value if it exists and is not blank
* run-on-custom-db.sh - script, which will create your JRC user and a database and run jrc_app container connected to the specified database

## Example

Let's say, you have 