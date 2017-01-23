## Prerequisites

  * redis server

  You will need to have a redis server (version `2.x` or greater) up and running.

  NOTE: **version 2.x** or greater required as Sockethub makes extensive use of the `BLPOP` and `RPUSH` commands.

  * node.js

  Node.js version `0.10.x` or higher is recommended.

## Install

    ~$ git clone git@github.com:sockethub/sockethub.git

## Setup

    ~$ cd sockethub/
    [~/sockethub]$ npm install

### Optional custom config

If you want to make changes to your configuration, copy the default config and make your changes:

    [~/sockethub]$ cp lib/default.json config.json

### Test

    [~/sockethub]$ npm test

  Verify all tests pass, then you should be good to go.

### Run

Normally, all you have to do to run sockethub is:

    [~/sockethub]$ bin/sockethub

However, at least for testing purposes, you may want to run it in debug mode (information logged to console) with examples enabled.

    [~?sockethub]$ DEBUG=sockethub* bin/sockethub --examples

As a shorthand for starting in debug mode, you can also just run:

    npm start

Once sockethub is running, assuming examples are enabled, you can visit `http://localhost:10550/examples/` and try out some basic example apps *(under development)*.

## Accessing Sockethub

* browse to http://localhost:10550/examples/ and play around with the examples

* to let your unhosted web app talk to your sockethub instance, follow [getting started](getting_started.md)

* be aware of http://dev.mensfeld.pl/2012/07/err-unknown-command-blpop-for-resque-redis-and-rails/


# Further reading

For an architectural overview of sockethub, see [[Architecture Overview]].

For details on using sockethub from your web app, see the [[Sockethub Client Overview]] and  [[Platform Overview]].

For creating your own sockethub platform, see [[Creating a Platform]].

