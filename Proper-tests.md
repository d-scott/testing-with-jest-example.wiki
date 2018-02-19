### Install `babel-preset-env`:
```bash
npm i -D babel-preset-env
```
And add a `.babelrc` file to your root:
```json
{
    "presets": ["env"]
}
```

### Add a file to test:
Create a `src` folder and add a `Person.js` file to it:

```javascript
class Person {
    set name(value) {
        this._firstName = value.first;
        this._lastName = value.last;
    }

    get name() {
        return {
            first: this._firstName,
            last: this._lastName
        };
    }

    sayHello() {
        let result = 'Hello';
        if (this._firstName) {
            result = `${result}, my name is ${this._firstName}`;
        }
        return result;
    }
}

export default Person;
```

### Add a test file:
Delete the `MyFirstTest.test.js` file you created in the previous step and add a `Person.test.js` file to the `tests` folder:

```javascript
import Person from '../src/Person';

describe('Person', () => {
    let instance = new Person();

    it('should return a name object with undefined props if name hasn\'t been set', () => {
        expect(instance.name).toEqual({
            first: undefined,
            last: undefined
        });
    });

    it('should say hello without an introduction if name hasn\'t been set', () => {
        expect(instance.sayHello()).toEqual('Hello');
    });
});
```

### Add coverage:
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