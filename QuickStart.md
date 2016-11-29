To get started clone the repo and cd into it:

`git clone https://github.com/shouston3/le.git && cd le`

Install the dependencies:

`npm i`

Run the build:

`npm run build`

Create a config.env file in the root with the following format:
```
DATABASE_USER=<username>
DATABASE_NAME=<dbname>
TEST_DATABASE_NAME=<testdbname>
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

Start the server:

`npm start`

Visit `http://localhost:4455`