Deployment can be quite easy if you follow these steps.


### Some dependencies ###

Before we start running some scripts you will need to have installed some dependencies.

#### MongoDB ####

Why do you need MongoDB?

Because it serves as storage for some of the services provided by the REST API. The roles, resources and permissions are stored directly into MongoDB using [node_acl](https://github.com/OptimalBits/node_acl), which provides [Access Control List](https://en.wikipedia.org/wiki/Access_control_list) functionality.
Mongoose stores the registered users and applications. It provides a schema-based solution to model the application data.

Start by downloading the [current stable MongoDB release](https://www.mongodb.org/downloads) and reading through the [MongoDB Node.js getting started guide](https://docs.mongodb.org/getting-started/node/).

You might also want to check out the [Mongoose documentation](http://mongoosejs.com/docs/guide.html) if you're going to change the source code.

#### NodeJS ####

Used as the base technology of this module. Go to its [download](https://nodejs.org/en/download/) page and follow the steps described there. This should have installed also the [Node Package Manager (npm)](https://www.npmjs.com/) needed to continue with the next steps.

##### Node-gyp #####

We depend on the module 'node-gyp' for NodeJS. More information about **[instalation](https://github.com/nodejs/node-gyp#installation)**

### Deployment commands ###

Now that you have MongoDB and Redis, you should launch their daemons before continuing with the next steps.

Assuming you already have forked the repository on http://github.com/e-ucm/rage-analytics-backend, you will need to open a console inside the forked repository folder and run some commands.

Take a look at the [available scripts](https://github.com/e-ucm/rage-analytics-backend/blob/master/package.json#L12) for a better understanding of the next commands.

#### Install ####

`npm install`

Will automatically download and install all the aditional [dependencies](https://github.com/e-ucm/rage-analytics-backend/blob/master/package.json#L22) required by this module so that we can run it correctly.

#### Setup ####

- Linux
`npm run fast-setup`
- Windows
`npm run fast-setup-win`

`fast-setup` will create the `config.js` and `config-test.js` files with this [default values](https://github.com/e-ucm/rage-analytics-backend/blob/master/config-values.js). These files are required for launching and running tests, more info. can be found [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/config-values.js#L3).

You may also be interested into `npm run setup` for a CLI interactive step by step configuration of the default values. Note that this script will also clean the whole users database before fininshing.

If you are interested in a more advanced configuration process, you can manually create two files (`config.js` and `config-test.js`) with the following [content](https://github.com/e-ucm/rage-analytics-backend/blob/master/config-example.js). Do this only if you know what you are configuring since this can create conflicts between the values of the two files, which will result into strange behaviors when launching the application or running the tests.

#### Routes ####

To automatically register the frontend module behind the A2 module run: `npm run roles-setup`
(Please notice that [A2](https://github.com/e-ucm/a2) must be up and running for this to work)

#### Test ####

- Linux
`npm test`
- Windows
`npm run test-win`

It's a good practice to run this command before deploying the service. If every test has passed successfully you can follow with the next step (registering the application).

If you want to [contribute](https://github.com/e-ucm/rage-analytics-backend/wiki/Contributing) with pull requests you should always run this command prior to creating the pull request to assure that your changes haven't broken any tests. [Travis CI](https://travis-ci.org/e-ucm/rage-analytics-backend) will automatically do this for you when the pull request is created. If the tests aren't passed successfully the pull request will not be considered ready and won't be accepted.

#### Register the application ####

`rage-analytics-backend` works as an [application](https://github.com/e-ucm/a2/wiki/Applications) for the [a2](https://github.com/e-ucm/a2) module. Before we start it we must register this module as an application in the `a2` module. 

There are two ways to do this:

1. Through the administrator interface. After [deploying a2](https://github.com/e-ucm/a2/wiki/Deployment) module and loging in as an administrator, we can create a new application (rage-analytics-backend) and assign the specific roles, resources and permissions required by this module. This can be a slow process, that's why we encourage you to use the second method.
2. [Deploying a2](https://github.com/e-ucm/a2/wiki/Deployment) and inside the `rage-analytics-backend` folder executing the following command: `npm run roles-setup`. This is the recommended (and also easiest) way to do it. This command will not only register this module as an application but will also create the [roles](https://github.com/e-ucm/rage-analytics-backend/blob/master/a-backend-roles.js) required for an optimal performance. Now every request to the `http://localhost:3000/api/proxy/gleaner/` will be [forwarded](https://github.com/e-ucm/a2/wiki/Proxy) to the `http://localhost:3300/api/` URL. E.g. `GET http://localhost:3000/api/proxy/gleaner/games` will be like a `GET http://localhost:3300/api/games`, more info. about the proxy and the reasons behind it can be found [here](https://github.com/e-ucm/a2/wiki/Proxy).

(`http://localhost:3000/api/` and `http://localhost:3300/api/` are default values and they can be changed in the config. files)

#### Start ####

`npm start`

Starts the service, check it out at `http://localhost:3300/`. You can start using the RESTful API provided by this module, such as the [collector](http://e-ucm.github.io/rage-analytics-backend/#api-Collector), [games](http://e-ucm.github.io/rage-analytics-backend/#api-Games) and [sessions](http://e-ucm.github.io/rage-analytics-backend/#api-Sessions) interface.

Congratulations, you've finished deploying rage-analytics-backend module!