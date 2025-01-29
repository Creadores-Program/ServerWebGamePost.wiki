# Installation
In your Html add this:
```html
<script src="https://cdn.jsdelivr.net/gh/Creadores-Program/ServerWebGamePost@1.2.0/browser/org/CreadoresProgram/ServerWebGamePost/client/ServerWebGamePostClient.js"></script>
```
> [!NOTE]
> If the server you want to query does not support HTTPS, you probably need to add the following tag to the header of your Html:
> ```html
> <!--Add more pages that you fetch separated by a space and replace example.com with the domain or ip where your ServerWebGamePost server is located-->
> <meta http-equiv="Content-Security-Policy" content="connect-src 'self' http://example.com">
> ```

# Create Server
Not supported!

# Create Client
## Processing Datapackets
You need to create a callback function. Something like that:
```js
function processDatapacks(datapack){
//datapack = json
}
```
## Send Datapackets
Simply in the ServerWebGamePostClient class Execute the sendDatapacket function

Something like that:
```js
//client = ServerWebGamePostClient
client.sendDataPacket(packet);
//packet = json
// Remember to also send the identifier key
```

## Create Instance
You must create a new ServerWebGamePostClient instance
```js
var client = new ServerWebGamePostClient(domain, port, isHttps);
// domain = String (server domain or IP)
// port = Number (Server port)
// isHttps= boolean (whether the server has HTTPS encryption or not)
client.processDatapacks = callback;
//callback = function(Callback in charge of handling data packets )
```