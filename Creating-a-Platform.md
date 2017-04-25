Creating platforms usually consists of finding `npm` modules which implement your functionality, then creating a Sockethub platform module which wraps the `npm` module and uses AS2.0 streams as a way of handling incoming requests from clients, translating those requests to send to the `npm` module, then returning AS objects back to the client.

## View source

* [IRC platform source](https://github.com/sockethub/sockethub-platform-irc/blob/master/index.js)
* [Feeds platform source](https://github.com/sockethub/sockethub-platform-feeds/blob/master/index.js)
* [XMPP platform source](https://github.com/sockethub/sockethub-platform-xmpp/blob/master/index.js)