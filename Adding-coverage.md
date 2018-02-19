### Add a Jest configuration file:
In your root folder, add a `jest.config.js` file:
```javascript
module.exports = {
    verbose: true,
    collectCoverage: true,
    collectCoverageFrom: [
        'src/**/*.js'
    ],
    coverageDirectory: './coverage'
};
```
All we're doing is telling Jest we want to collect coverage, where to collect coverage from i.e. what files to instrument, and where to output our coverage data. We've also added a flag to enable verbose output (a nice-to-have but not needed for coverage).

### Run the tests:
```bash
npm test
```
You should see something resembling the following:
```
 PASS  test/Person.test.js
  Person
    ✓ should return a name object with undefined props if name hasn't been set (4ms)
    ✓ should say hello without an introduction if name hasn't been set (1ms)

-----------|----------|----------|----------|----------|-------------------|
File       |  % Stmts | % Branch |  % Funcs |  % Lines | Uncovered Line #s |
-----------|----------|----------|----------|----------|-------------------|
All files  |    57.14 |       50 |    66.67 |    57.14 |                   |
 Person.js |    57.14 |       50 |    66.67 |    57.14 |            3,4,17 |
-----------|----------|----------|----------|----------|-------------------|
Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        1.608s
Ran all test suites.

Process finished with exit code 0
```

### Woop:
You now have coverage information that you can open in a browser (just open `coverage/lcov-report/index.html` in your browser of choice). How easy was that!