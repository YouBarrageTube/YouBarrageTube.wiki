# Running on Local Machine

## Build Frontend 

In the project directory, input the following command:

```bash
cd client
npm install
npm run build
```

## Set up Backend

First we need to install and start [MongoDB](https://www.mongodb.com/).

```bash
brew install mongodb
mongod
```
Then start the server.

```bash
cd server
npm install
node app.js
```

You can see the following output if sever is running successful:
```bash
Express server is up on port 3000
Database Linked.
```

## Open the Website

In the browser visit [localhost:3000](http://localhost:3000).