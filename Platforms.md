A platform implements a specific protocol, blah blah

## Common verbs for platforms

* `init` -- notifies the platform that a new session has been created (do we need this?)
* `subscribe` -- tells the platform that the session is interested in incoming data from this platform, receives "credentials"
* `message` -- sends the f***ing message
* `presence` -- says "here I am" to the platform (optionally passing details such as status type & message)