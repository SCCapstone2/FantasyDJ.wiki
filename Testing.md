## Ionic 2/Typescript/Angular 2

We are using Karma and Jasmine to run our tests in the Ionic part of the project. The tests are located throughout the code as `*.spec.ts` files residing in the same directories as the typescript files they are testing. They are collected by Karma and run using Jasmine via the main [test.ts](https://github.com/SCCapstone2/FantasyDJ/blob/master/src/test.ts), as described in [karma.conf.js](https://github.com/SCCapstone2/FantasyDJ/blob/master/karma.conf.js).

As of Feb 3, there are three spec files: [about.spec.ts](https://github.com/SCCapstone2/FantasyDJ/blob/master/src/pages/about/about.spec.ts), [home.spec.ts](https://github.com/SCCapstone2/FantasyDJ/blob/master/src/pages/home/home.spec.ts), and [song-provider.spec.ts](https://github.com/SCCapstone2/FantasyDJ/blob/master/src/providers/song-provider.spec.ts)

There are also files for mock services in the [providers](https://github.com/SCCapstone2/FantasyDJ/tree/master/src/providers) package, clearly indicated with the pattern `*.mock.ts`.

To run, make sure that all necessary dependencies are installed via npm and then run `npm test`.

## Python

We are using pytest to run unit tests in the housekeeping process. These are located in [housekeeper/tests] (https://github.com/SCCapstone2/FantasyDJ/tree/master/housekeeper/tests).