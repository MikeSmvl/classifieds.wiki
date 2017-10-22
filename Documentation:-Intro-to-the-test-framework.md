# Unit testing [Draft mode]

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

Different layers of testing will be performed and some of them are a real challenge.
Example:
1. Testing firebase connection
2. Testing actions and mutations layers
3. Testing the Vue components

Reference link:
https://vuex.vuejs.org/en/testing.html
