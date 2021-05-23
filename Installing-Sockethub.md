## Prerequisites

  * redis server

  You will need to have a Redis server (version `2.x` or greater, as Sockethub makes extensive use of the `BLPOP` and `RPUSH` commands) up and running.

  * node.js

  Node.js version `0.10.x` or higher is recommended.

  * lerna.js

The sockethub repo is a monorepo managed by lerna.js, it's recommended to have lerna installed globally:

    npm install -g lerna

 * yarn

## Install

    git clone git@github.com:sockethub/sockethub.git

## Setup

    cd sockethub/
    lerna bootstrap

### Optional custom config

If you want to make changes to your configuration, copy the default config and make your changes:

    cp packages/sockethub/src/default.json packages/sockethub/config.json

### Test

    lerna run test

  Verify all tests pass, then you should be good to go.

### Run

Normally, all you have to do to run Sockethub is:

    yarn run start

However, at least for testing purposes, you may want to run it in debug mode (information logged to console) with examples enabled.

    yarn run dev

Once Sockethub is running, assuming examples are enabled, you can visit `http://localhost:10550/examples/` and try out some basic example apps *(examples are extremely basic)*.

## Accessing Sockethub

* Browse to http://localhost:10550/examples/ and play around with the examples

* To let your unhosted web app talk to your Sockethub instance, follow [getting started](getting_started.md)


# Further reading

For an architectural overview of Sockethub, see [[Sockethub Architecture]].

For details on using Sockethub from your web app, see the [[Sockethub Client Overview]] and  [[Platform Overview]].

For creating your own Sockethub platform, see [[Creating a Platform]].

