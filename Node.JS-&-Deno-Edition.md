# NPM
In your script add this with NPM installed

npm Command:
```shell
npm install https://github.com/Creadores-Program/ServerWebGamePost/releases/download/1.2.0/ServerWebGamePost-1.2.0.Nodejs.Edition.tgz
```

## Node.js
package.json:
```json
"dependencies":{
  "ServerWebGamePost": "1.2.0"
}
```

Script:
```js
const ServerWebGamePost = requiere("ServerWebGamePost");
```

## Deno:
deno.json:
```json
{
  "nodeModulesDir": true
}
```

Script:
```js
import { createRequire } from "node:module";
const require = createRequire(import.meta.url);
const ServerWebGamePost = require("ServerWebGamePost");
```

# Create Server

## Processing Datapackets
You need to create a callback function. 
Something like that:
```js
function processDatapacks(datapack){
//datapack = json
}
```

## Send Datapackets
You can use the sendDataPacket function of the Server class:
```js
//server = ServerWebGamePost.Server Instance
server.sendDataPacket(datapack.identifier, {
  key: "data..."
});
//first argument = String(client identifier), Second argument = json(Datapacket)
```

## Ban IP
You can ban IPs with the banIp and unbanIp functions in ServerWebGamePost.Server class (The IP is String and is only that argument)

## Filter Origins
If you never run filter origins the origin header will be "*" if you run it it will only accept the given origins (Origin Header) The functions addFilterOrigin and removeFilterOrigin in ServerWebGamePost.Server class only accept one string argument.

## Create Instance 
You must create a new ServerWebGamePost.Server instance
```js
var Server = new ServerWebGamePost.Server(port, imgSrc, procecerDatapacks);
// port = Number(port where the server will open), imgSrc String (Server icon directory can be null), procecerDatapacks function(Callback for handling data packets)
```

## Implement HTTPS encryption
If you want to implement HTTPS just use the http API

Get the http server:
```js
//server = ServerWebGamePost.Server instance
server.getHttpServer();
```
## Stop server
just run the stop function in the Server class

# Create Client
## Processing Datapackets
Same as the server
```js
function processDatapacks(datapack){
//datapack = json
}
```
## Send Datapackets
Simply in the ServerWebGamePost.Client class Execute the sendDatapacket function

Something like that:
```js
//client = ServerWebGamePost.Client
client.sendDatapacket(packet);
//packet = json
// Remember to also send the identifier key
```
## Create Instance
You must create a new ServerWebGamePost.Client instance
```js
var client = new ServerWebGamePost.Client(domain, port, isHttps);
// domain = String (server domain or IP)
// port = Number (Server port)
// isHttps= boolean (whether the server has HTTPS encryption or not)
client.processDatapacks = callback;
//callback = function(Callback in charge of handling data packets )
```