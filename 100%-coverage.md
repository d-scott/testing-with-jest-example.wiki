### Update test file:
Add some more tests to `Person.test.js`:

```javascript
import Person from '../src/Person';

describe('Person', () => {
    let instance = new Person();

    describe('before setting name', () => {

        it('should return a name object with undefined properties', () => {
            expect(instance.name).toEqual({
                first: undefined,
                last: undefined
            });
        });

        it('should say hello without an introduction', () => {
            expect(instance.sayHello()).toEqual('Hello');
        });

    });

    describe('after setting name', () => {

        beforeAll(() => {
            instance.name = {
                first: 'Joe',
                last: 'Bloggs'
            };
        });

        it('should return a name object with defined properties', () => {
            expect(instance.name).toEqual({
                first: 'Joe',
                last: 'Bloggs'
            });
        });

        it('should say hello with an introduction', () => {
            expect(instance.sayHello()).toEqual('Hello, my name is Joe Bloggs');
        });

    });

});
```

### Run the tests again:
```bash
npm test
```
Output:
```
 PASS  test/Person.test.js
  Person
    before setting name
      ✓ should return a name object with undefined properties (5ms)
      ✓ should say hello without an introduction (1ms)
    after setting name
      ✓ should return a name object with defined properties (1ms)
      ✓ should say hello with an introduction

-----------|----------|----------|----------|----------|-------------------|
File       |  % Stmts | % Branch |  % Funcs |  % Lines | Uncovered Line #s |
-----------|----------|----------|----------|----------|-------------------|
All files  |      100 |      100 |      100 |      100 |                   |
 Person.js |      100 |      100 |      100 |      100 |                   |
-----------|----------|----------|----------|----------|-------------------|
Test Suites: 2 passed, 2 total
Tests:       5 passed, 5 total
Snapshots:   0 total
Time:        1.957s
Ran all test suites.

Process finished with exit code 0
```

### Woop:
You should now have what all Javascript developers strive for; 100% test coverage! We're going to try and keep it at 100% from now on :)