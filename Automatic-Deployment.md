# Automatic Deployment
This repo has set up a push event webhook, which means when there's a new push, the server will automatically pull the latest version and run on it. Also, the sever has ensured the process of this webhook listener and the real website will not be killed by using [forever](https://github.com/foreverjs/forever) module.

## deploy.js file

```node
var http = require('http');
var createHandler = require('github-webhook-handler');
var handler = createHandler({path: '/', secret: '$KEY'});

//need to replace $KEY with your real secret key.
function run_cmd(cmd, args, callback) {
  var spawn = require('child_process').spawn;
  var child = spawn(cmd, args);
  var resp = "";
  child.stdout.on('data', function (buffer) {
    resp += buffer.toString();
  });
  child.stdout.on('end', function () {
    callback(resp)
  });
}

http.createServer(function (req, res) {
  handler(req, res, function (err) {
    res.statusCode = 404;
    res.end('no such location')
  })
}).listen(3001);

handler.on('error', function (err) {
  console.error('Error:', err.message)
});

handler.on('push', function (event) {
  console.log('Received a push event for %s to %s',
    event.payload.repository.name,
    event.payload.ref);
  run_cmd('sh', ['./deploy.sh'], function (text) {
    console.log(text)
  });
});

handler.on('issues', function (event) {
  console.log('Received an issue event for % action=%s: #%d %s',
    event.payload.repository.name,
    event.payload.action,
    event.payload.issue.number,
    event.payload.issue.title)
});
```
## deploy.sh file

```bash
cd ../..
git reset --hard
git pull
forever restart 1
```