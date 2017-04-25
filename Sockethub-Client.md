This page offers an introduction to using the Sockethub Client in a Web Application.

## Adding/loading the client

To create a Sockethub Client object you must include the `sockethub-client.js` code that *is provided by the sockethub server you wish to connect to*.

```html
...
<script src="http://sockethub.example.org:10550/sockethub-client.js"></script>
...
<script>
var sc = new SockethubClient(io('http://sockethub.example.org:10550', { path: '/sockethub' }));
</script>
```

_Note: You can also include the client library in your application, but loading it from the Sockethub server ensures that the selected server is API-compatible with the client you load._

## Events

* failure
* completed
* message

Example:
```javascript
sc.socket.on('message', function (msg) {
   // process incoming messages
});
```

## Creating and Updating Activity Objects

An Activity Object can be thought of as an entity of some sort, the type of entity is defined by the `@type` property (common properties are `room` or `person`). A user is an Activity Object of type `person` and can be created or updated in the same manner, by calling the `sc.ActivityStreams.Object.create` method. 

```javascript
sc.ActivityStreams.Object.create({
  '@id': "xmpp://foobar@jabber.org/Home", 
  '@type': "person",
  displayName: username,
  url: "http://sockethub.org",
  image: {
    url: "http://example.org/image.jpg",
    mediaType: "image/jpeg",
    width: 250,
    height: 250
  }
});
```

This will register an object that can then be referenced in shorthand by just the `@id` value. The Object will live both in the client and on the server to minimize the amount of traffic needing to be sent from server to client for all messages and other communication. 

## Credentials

When you want to connect to a service using Sockethub, in most cases you have to tell Sockethub who you want to connect as. In order to do this, you must first have registered what is known as a "Credential Object" with Sockethub which is stored encrypted using a URI as a key to access it going forward.

```javascript
sc.socket.emit('credentials', {
  actor: "xmpp://foobar@jabber.org/Home",
  context: "xmpp", // or whichever platform this credentials object is intended for
  object: {
    '@type': 'credentials',
    server: 'jabber.org',
    username: 'foobar',
    password: '123456',
    port: 5222,
    resource: 'Home'
  }
});
```

In the above case, you've only had to specify the value of the `@id` string for the `actor` property, rather than a full object, because you've already defined that actor as an Activity Object. Alternatively, you could define the full actor object. 

**NOTE:** In the above example all you've done is registered a "Credentials Object" with the Sockethub service. Sockethub has not taken any action to verify or authenticate yet. The credentials object is stored in an encrypted store and can only be accessed by this session. 

**IMPORTANT:** For details on each-platforms credential object (they all need different information that is specific to the service they are offering) See the respective platforms github repository and `API.md`. A (hopefully up-to-date) list can be found at [Using Platforms](Using-Platforms).

## Connect

After you have defined the credentials, you can connect to the service (if necessary/possible for that platform). You can do this by sending a message to Sockethub, indicating you want to connect:

```javascript
sc.socket.emit('message', {
  '@type': 'connect',
  context: 'xmpp',
  actor: "xmpp://foobar@jabber.org/Home"
});
```

When Sockethub receives the above `connect` message, and a matching credentials store object exists, a connection will be attempted by the platform. The results will be returned on the `completed` event handler:

```javascript
sc.socket.on('completed', function (msg) {
  if (msg.type === 'connect') {
    // connect job was completed
  }
});
```

If there was an error of some sort, the `failure` event should be triggered.

**NOTE:** If you want to know more about how Sockethub and its platforms handle the `credentials` object, session persistence, authentication and security, see the [Node Connection Manager](https://github.com/silverbucket/node-connection-manager) library, [Creating a Platform](https://github.com/sockethub/sockethub/wiki/Creating-a-Platform).

## Going further

From here on out, using the client is just a series of sending `message` objects to Sockethub and listening for `completed` or `failure` events (responses to your messages), as well as listening to incoming `message` events (other incoming data).

To see what kind of messages you can send to the platform you're using, see that platform's documentation (There should be an API.md for each of the platforms, listing the `@type` methods that are implemented, along with example JSON AS objects to use as a starting reference. For a list of links to platform API.md files, see [Using Platforms](https://github.com/sockethub/sockethub/wiki/Using-Platforms).

## See Also

* The [activity-streams.js](https://github.com/silverbucket/activity-streams.js) library
* [Node Connection Manager](https://github.com/silverbucket/node-connection-manager) library 
* [Using Platforms](https://github.com/sockethub/sockethub/wiki/Using-Platforms)
* [Creating a Platform](https://github.com/sockethub/sockethub/wiki/Creating-a-Platform)
