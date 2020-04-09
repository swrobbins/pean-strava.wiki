.vscode/launch.json file:
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [          
        {
            "type": "node",
            "request": "attach",
            "name": "Attach to NodeJS in Docker",
            "protocol": "inspector",
            "port": 9229,
            "restart": true,
            "localRoot": "${workspaceFolder}/express-server",
            "remoteRoot": ".",
            "skipFiles": [
              "<node_internals>/**/*.js",
            ]
          }
    ]
}
```
Since we're debugging while running Docker, we needed to add "- 9229:9229" to the backend section of the docker-compose.yaml file
```
backend:
    build: express-server
    ports:
      - "3000:3000"
      - "9229:9229"
    container_name: back-container
    #restart: always
    volumes:
      - ./express-server:/usr/src/app
      - /usr/src/app/node_modules # exclude from volume
    links:
      - database
```
Finally in the package.json file in the express-server folder we needed to include, "--inspect=0.0.0.0:9229" in the top section of the file.
Adding "--inspect=0.0.0.0:9229" causes Node to start in debug mode
```
{
  "name": "express-server",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "nodemon --inspect=0.0.0.0:9229 server.js"
  },
\\\