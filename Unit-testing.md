# Unit testing

The application uses the Mocha and Chai for the unit testing. 
- Mocha is a testing framework for JavaScript.
- Chai  is an assertion library which can be used with Mocha.

Since the information available online relating to the Mocha and Chai are difficult to digest, this page has been created to provide an overview of the framework and help get started quickly.

## Adding the Mocha and Chai module

Run the following command :/> npm install --save-dev mocha chai

This command will download and install the desired module from the npm packages and update the package.json file for the dependencies version.

## Package structure

The package is structured as follows: **build**, **config**, **node_modules**, **src**, **static **and **test**. The only ones which are important for this tutorial are **src**, which will hold our application code, and **test**.

Modify the package.json file, scripts section and add the following code:

_**"test": "mocha test/**/*.spec.js --recursive"**_

This command tells mocha to look in the test directory and recursively for any file with a .spec.js extension.

## Running the test
To run the test, use the following command :/>  _**npm run test**_

## Layers of testing
Different layers of testing can be performed and some of them are a real challenge.
Example:
1. Testing firebase connection
2. Testing actions and mutations layers
3. Testing the Vue components

## Focus on the action layer
Our business logic lies in the actions layer, as a result most of our unit testing is based on this class. Our testcases focus mostly on 3 components of the application.

1. User component
2. Ad component
3. Category component

## Issues #1: Testing promises
Most of our api uses promises to perfom actions to the database and data manipulation. Mocha needs to be adapted to handle promises and be able to test the return results.

### Solution
For our testing, the "chai-as-promise" module has been integrated and to handle asynchronous calls the "done", anonymous function must be used for testing otherwise the unit test hangs and do not pass through the callback.

## Issues #2: Adding a test suite to handle all the tests

### Solution
A testsuite page "actions.suite.spec.js" contains all the components testcases which are loaded before running the testcases.

1. actions.category.spec.js - for testing the category feature
2. actions.user.spec.js - for testing the user authentication feature
3. actions.getters.spec.js - for testing the getters layers
4. actions.ad.spec.js - for testing the ad feature

## Issues #3: Firebase server hangs

### Solution
A "process.exit()" has been added in the testsuite to handle an issue in the firebase server database api which does not release the persistent connection once a connection is made to the default database.

Reference link:
https://vuex.vuejs.org/en/testing.html
