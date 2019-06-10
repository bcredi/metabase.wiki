# Bcredi Metabase Deployment
First of all, we are using the method of deployment creating the .jar file using a metabase deployment command.

1. First, you should commit and merge our updates, in the project folder, run:
- `docker build -t metabase .`
2. After that, run the command:
- `docker run -d -p 3000:3000 metabase`