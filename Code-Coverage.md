# Code Coverage

The application uses the Istanbul and nyc modules to produce the code coverage report for the unit testing. 
- Istanbul is a code coverage tool for JavaScript.
- Nyc is a command line interface for istanbul.

  Istanbul instruments the ES5 and ES2015+ JavaScript code with line counters, so that we can track how well our unit-
  tests works well with our codebase.

## Adding the Istanbul and Nyc module

Run the following command :/> npm install --save-dev Istanbul nyc

This command will download and install the desired module from the npm packages and update the package.json file for the dependencies version.

## Package structure

Modify the package.json file, scripts section and add the following code:

_**"test": "nyc --reporter=html --reporter=text mocha test/**/*.spec.js --recursive"**_

This command tells mocha to look in the test directory and recursively for any file with a .spec.js extension.

## Running the test
To run the test, use the following command :/>  _**npm run test**_

Example of code coverage after we ran our test: 
![Test Results](https://i.imgur.com/IYYJaPI.png)

Once testing is completed, nyc generates html reports under the coverage folder:
![Code Coverage](https://i.imgur.com/BOmxAP0.png)

Reference link:
https://istanbul.js.org/