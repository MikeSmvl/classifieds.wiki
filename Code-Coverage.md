# Code Coverage

The application uses the Istanbul and Nyc modules to produce the code coverage report for the unit testing. 
- Istanbul is a code coverage tool for JavaScript.
- Nyc is a command line interface for Istanbul.

After detailed analysis of coverage tools, Istanbul and nyc are appropriate for nodejs applications. 

Istanbul instruments the ES5 and ES2015+ JavaScript code with line counters, so that our unit-tests works well with our codebase.

## Adding the Istanbul and Nyc module

Run the following command :/> npm install --save-dev Istanbul nyc

This command will download and install the desired module from the npm packages and update the package.json file for the dependencies version.

Next, the package.json file needs to be modified, by adding the following code:

_**"test": "nyc --reporter=html --reporter=text mocha test/**/*.spec.js --recursive"**_

This command "test" is a short hand way to run the unit tests through mocha and then produces a report for the code coverage by using Istanbul.

## Running the test
To run the test, use the following command :/>  _**npm run test**_

Once the unit tests are executed, nyc generates a package named "coverage" under the root folder which contains an index.html report of the code coverage part.

## Output Report Summary
A detailed summary of the files parsed and the percentage covered can be seen through the console output. Find below an example of the report that is produced.

Example of files parsed and percentage of code covered, a detailed summary: 

![Test Results](https://i.imgur.com/IYYJaPI.png)

Example of a report produced for the coverage:

![Code Coverage](https://i.imgur.com/BOmxAP0.png)

## References
Link:
https://istanbul.js.org/

https://www.npmjs.com/package/nyc
