A platform implements a specific protocol, blah blah

## Common verbs for platforms

_These are methods called from the client through 'commands'_

* `subscribe` -- tells the platform that the session is interested in incoming data from this platform, receives "credentials"
* `unsubscribe` -- stop listening for messages of given creds
* `message` -- sends the f***ing message
* `presence` -- says "here I am" to the platform (optionally passing details such as status type & message)

## Other platform methods

_These are special methods called by the listener_

* `cleanup` -- called when a session is terminated. Should clean up all platform-local data associated with that session (such as close connections, stop polling, ...)
