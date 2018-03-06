### Install Jest:
```bash
npm i -D jest babel-jest
```
The Jest documentation states that `babel-jest` is installed as part of Jest, so you shouldn't have to install it manually. However, I found that unless I explicitly installed it as above, Jest would not be able to interpret `import` & `export` statements.

### Write a test:

Create a `tests/MyFirstTest.test.js` file:
```javascript
describe('My First Test', () => {
    
    it('should run a test', () => {
        expect(true).toEqual(true);
    });
    
});
```

### Run the test:

Update the `script.test` command in your `package.json` to run Jest:
```json
"scripts": {
    "test": "jest"
}
```
Then run it:
```bash
npm test
```

### Woop:

```
PASS  test/MyFirstTest.test.js
  My First Test
    ✓ should run a test (4ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        7.426s
Ran all test suites.
```

You have Jest up and running!