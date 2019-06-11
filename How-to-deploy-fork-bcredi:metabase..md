# Bcredi Metabase Deployment
First of all, we are using the method of deployment creating the .jar file using a metabase deployment command.

1. First, you should commit and merge our updates, edit file `bin/start` with our metabase postgres variables.
```
MB_DB_TYPE   =   $DBTYPE
MB_DB_DBNAME =   $DBNAME
MB_DB_PORT   =   $DBPORT
MB_DB_USER   =   $DBUSER
MB_DB_PASS   =   $DBPASS
MB_DB_HOST   =   $DBHOST
```

2. At the project folder, run:
- `docker build -t metabase .`
3. After that, run the command:
- `docker run -d -p 80:3000 metabase`