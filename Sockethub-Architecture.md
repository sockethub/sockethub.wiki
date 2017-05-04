# Sockethub architecture overview

Sockethub is an abstraction layer on top of the many different protocols of the web. Although the project is still young and only a small portion of the planned APIs are supported (the logic of which is contained in what are known as *platforms*), the goal is to continue to improve platform coverage over time.

Here is a basic, and generalized, visual of the sockethub architecture.

![architecture overview](http://sockethub.org/res/img/architecture_overview.svg)

## Components

There are 5 major components of sockethub. The *core*, the *job queue*, the *worker*, the *session* object, and the *platforms*.

### Core

_Caveat: Called "Dispatcher" in the above diagram_

`lib/sockethub.js`

This file handles the following tasks:

* Initializing socket.io
* Initializing kue (for job queueing) 
* Handle incoming and outgoing messages to/from the client
    - routing through middleware
    - passing to schema validator
    - encrypting/decrypting messages
* Encrypting and storing credential data
* Initializing Workers

### Job Queue

Encrypted job store using the kue node module.

### Worker

_Caveat: Called "Listener" in the above diagram_

For every new WebSocket connection a worker is instantiated.

The worker waits for jobs on the Redis queue. When they arrive it passes the job to the correlating platform. It also handles creating session objects, which are passed in during platform initialization. 

Job results are sent back to the client either in the form of a completed/failed job, or in the form of a new message (from the platform to the client).

### Session

There is a session instance for each unique platform. The Session object contains all of the session-specific configuration and is the only way to access any data given or received for that platform.

Sessions are created by the Worker, and passed in to a platform during it's initialization.

For more information see [[Session Object]]

### Platforms

The Platforms are pluggable modules which handle all of the details of taking a job (in the form of a JSON Activity Streams onbject) and carrying out the task. In addition any data from the platform to the client must be represented in the form of a JSON Activity Streams object.

For more information see [[Creating a Platform]]

## Platform support

See the [[https://github.com/sockethub/sockethub/blob/master/README.md](README)] for an up-to-date list of supported platforms.
