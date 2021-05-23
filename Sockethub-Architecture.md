Sockethub is an abstraction layer on top of the many different protocols of the web. Although the project is still young and only a small portion of the planned APIs are supported (the logic of which is contained in what are known as *platforms*), the goal is to continue to improve platform coverage over time.

Here is a basic, and generalized, visual of the sockethub architecture.

![architecture overview](http://sockethub.org/res/img/architecture_overview.svg)

## Components

There are 5 major components of sockethub. The *core*, the *job queue*, the *worker*, the *session* object, and the *platforms*.

### Core

_Caveat: Called "Dispatcher" in the above diagram_

`packages/sockethub/src/sockethub.js`

This file handles the following tasks:

* Initializing socket.io
* Initializing `Bull` (for job queueing) 
* Handle incoming and outgoing messages to/from the client
    - routing through middleware
    - passing to schema validator
    - encrypting/decrypting messages
* Encrypting and storing credential data

### Job Queue

Encrypted job store using the `Bull` node module.

### PlatformInstance

_Caveat: Called "Listener" in the above diagram_

For every new WebSocket connection + Platform, a PlatformInstance is instantiated.

The instanec waits for jobs on the Redis queue. When they arrive it passes the job to the correlating platform. 

Job results are sent back to the client either in the form of a completed/failed job, or in the form of a new message (from the platform to the client).


### Platforms

The Platforms are pluggable modules which handle all of the details of taking a job (in the form of a JSON Activity Streams object) and carrying out the task. In addition any data from the platform to the client must be represented in the form of a JSON Activity Streams object.

For more information see [[Creating a Platform]]

## Platform support

See the [README](https://github.com/sockethub/sockethub/blob/master/README.md) for an up-to-date list of supported platforms.
