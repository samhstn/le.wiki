    ├── app
        ├── webpack.config.js
        ├── production  # Webpack bundled files
        └── src
            ├── js
                ├── actions
                ├── reducers
                ├── routes
                ├── container
                ├── components
                └── main.js
            └── scss
    ├── api
        ├── server.js  # Main server sourcing everything in routes and plugins
        ├── index.js  # To start the server
        ├── routes
        └── plugins
    ├── db
        ├── redis
            ├── redis.js  # Redis client
            └── helperFunctions
        └── psql
            ├── psql.js  # Postgres client
            └── helperFunctions
    ├── test  # Follows the same folder structure
    ├── tools  # Hooks and shell scripts
    ├── LICENSE
    └── README.md